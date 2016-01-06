# `T-SQL` Communication between Microsoft Access and R-package `RODBC`

## Modifying Access-developed `SQL` queries for use by R-package `RODBC`

Report generation via the Platform requires communication between the underlying R code and the Access databases housing the data.  The 32-bit R-package `RODBC` performs the link between these two systems, allowing for `SQL`-type queries to be sent from R to Access.  The resulting queries, once completed and housed in the Access database, can then be read into R.  

Examples of original Access `SQL` queries that have been processed for use in R can be found in the `Code` section of this repository.  All have a prefix of `Qry`, a suffix of `.sql`, and have text-file icons.  Use these as a guide when updating any new batch of `SQL` code.  

In this project, Connie Shannon, a CAMP RST contractor, writes all Access queries for use in the R code.  However, her queries are not generally readable by R (and `RODBC`) for direct use in R scripts.  Modifications must first be made to text files containing her queries.  This list attempts to enumerate the necessary changes.  

1.  **Comments**  Most `SQL` scripts developed by Connie contain helpful comments.  While helpful, `RODBC` must be made to recognize that these are in fact comments, and not developed `SQL` strings.  Use a double hyphen (`--`) to demonstrate to `RODBC` a comment for which processing is unnecessary.  For example, 

        -- This is a comment and won't be read

    would communicate to `RODBC` that this particular line should be skipped, whereas

        SELECT * FROM THIS.TABLE.HERE

    forces `RODBC` to act.  Note that double hyphens need only be entered on the left.  Additionally, the space following the double hyphen is unnecessary.  However, it makes comments more readable.  

2.  **Variables**  Many `SQL` queries developed for the Platform require subsetting the data to chinook salmon via `SQL WHERE` clauses.  However, in most cases, if not all, the R code has been developed to allow for selection of any piscine species.  This means that the `WHERE` clause is a variable set by the user.  It also means that this variable quantity must be passed from R to Access.  Within the database, chinook salmon have the character identifier `'161980'`.  

    In Connie's queries, `WHERE` statements for chinook salmon are identified via this identifier.  However, because the R code has been developed to allow this value to vary, Connie's `SQL` code must be adapted to take variable values in `RODBC`.  To do this, change all instances of `'161980'` to `'R.TAXON'`.  The appellation `R.TAXON` reflects the R-code name for the species variable, and is how a variable quantity is communicated to Access.  

    So, specifically, in any developed `SQL`, change all instances of 

        CatchRaw.taxonID = '161980'

    to 

        CatchRaw.taxonID = 'R.TAXON'.

3.  **`INTO SQL` Statements**  Queries for use in the Platform are developed for multiple use.  This means that once a query for one set of criteria is created, the code must be able to recreate a new query, based on separate criteria, without error.  Practically, this means that different queries must be able to overwrite resultant tables in Access databases flawlessly.  The way that Access and RODBC does this varies;  this necessitates more complex changes to `SQL` code developed by Connie.  

    Within Access, the use of the `SQL` keyword `INTO` forces a table that currently exists to be dropped, while also recreating whatever table data are to be place into.  For example, suppose within Access a query generates a final table named `Table_fish`.  Now, however, a new query is generated, also within Access, creating a new `Table_fish`.  The new `Table_fish` overwrites the old `Table_fish`;  Access does this via `SQL` code resembling

        SELECT * INTO Table_fish FROM Table_helper;

    where the special keyword `INTO` deletes out the old `Table_fish` and replaces it with the new version.  Syntax of this nature *must* be modified for use in `RODBC` R code -- the `INTO` statement does not work in quite this way.  While `RODBC` will create the named table, it won't first delete out its previous version.  This must be done explicitly.  

    To work around this, use a `DROP TABLE` statement.  Then, the use of the `INTO` statement will work within R.  Explicitly, modifying the code block above, write 

        DROP TABLE Table_fish;
        SELECT * INTO Table_fish FROM Table_helper;

 as two separate `SQL` queries, where the semi-colon `;` demonstrates the end of a `SQL` query.  

    One final to-do is required.  Once a `SQL` query has been modified to include a `DROP TABLE` statement, an initial table must then be produced in all Access databases in which the query is to be run.  Practically, the first time this particular query is run, `SQL` cannot drop the table `Table_fish` because it will not exist yet, not having been created yet.  To work around this, from within Access, copy and paste any one of the existing tables, and rename it to the name of the final table, which in this case, is `Table_fish`.  Note that some queries create multiple interim tables.  These may also need to be modified via `DROP TABLE` statements.  On completion, the modified `SQL` will be fooled into having a table to delete, and will work as intended.  

4.  **`INSERT INTO`** [Not sure] add records to an empty table?  not sure i remember this exactly. 

5.  **Dates** [Not sure] Maybe these have to have preceding and antecedent `#`-signs added to them, along with specific values replaced by variable names.  



## Running `SQL` Queries via R-package `RODBC`

The R code utilized in the Platform utilizes a certain sequence of steps in order to query against an Access database from within R.  First, the `RODBC` package must be loaded.  Additionally, R must be made aware of the location of the Access database of interest.  Here, the database specific for the American river is used.  Additionally, the Platform version tied to 11/30/2015 is identified for development.  

    library(RODBC)
    setwd("\\\\LAR-FILE-SRV/Data/PSMFC_CampRST/ThePlatform/CAMP_RST20151130/R-Interface/")
    db.file <- "..\\Data\\TestingDBs\\CAMPAmerican2013_2015Database_23June2015\\CAMP.mdb"
    db <- get( "db.file", env=.GlobalEnv ) 

Following the setting of a working directory, the use of `..` communicates to R to move one folder up from the working directory, while `\\` communicates to then move one folder down.  

Next, with `RODBC` loaded, open communication between R and Access, run your specified query, fetch its results, and then check the results for any errors.  Note that the `F.run.sqlFile` and `F.sql.error.check` functions are specific to the Platform, while functions `odbcConnectAccess` and `sqlFetch` originate from `RODBC`.  Additionally, note that `"TempSumUnmarkedByTrap_Run_X_final"` is the final table originating from the running of query `"QryNonValidFishing.sql"`.  Here, this particular query finds all fishing instances that ended up being thrown out, due to tainted sampling data.   

    ch <- odbcConnectAccess(db)
    F.run.sqlFile( ch, "QryNonValidFishing.sql", R.TAXON=taxon )         
    nvCatch <- sqlFetch( ch, "TempSumUnmarkedByTrap_Run_X_final" )
    F.sql.error.check(nvCatch)

Finally, following query completion, be sure to close the connection.  

    close(ch)

At this point, the queried result is available for further manipulation.  Here, data frame `nvCatch` could then be used in subsequent analyses.  


## Hierarchical `SQL` Queries

Often, queries developed by Connie assume the existence of other historical queries.  This means that before a new particular set of `SQL` code can be run, previously developed `SQL` code must also be run.  For example, the development of unmarked Chinook lifestages requires results from the query-run of `QryBuildReportCriteria` to obtain interim table `TempReportCriteria_Trapvisit`.  It also needs results from query `QrySamplePeriod` to obtain interim table `TempSamplingSummary`.  Once the query for unmarked Chinook lifestages is modified for R, as described above, and perhaps called `QryUnmarkedChinookLifestages.sql`, these three could then be run together, in sequence, via code such as 

    library(RODBC)
    setwd("\\\\LAR-FILE-SRV/Data/PSMFC_CampRST/ThePlatform/CAMP_RST20151130/R-Interface/")
    db.file <- "..\\Data\\TestingDBs\\CAMPAmerican2013_2015Database_23June2015\\CAMP.mdb"
    db <- get( "db.file", env=.GlobalEnv ) 
    ch <- odbcConnectAccess(db)
    F.run.sqlFile( ch, "QryBuildReportCriteria.sql", R.TAXON=taxon )         
    F.run.sqlFile( ch, "QrySamplePeriod.sql", R.TAXON=taxon )     
    F.run.sqlFile( ch, "QryUnmarkedChinookLifestages.sql", R.TAXON=taxon )  
    lsCatch.df <- sqlFetch( ch, "TempSumUnmarkedByTrap_Run_Final2" )
    F.sql.error.check(lsCatch.df)
    close(ch)

to obtain necessary data for futher analysis.  