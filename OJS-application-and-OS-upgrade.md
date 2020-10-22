### journals-qa.uc.edu:
> ~1. - [x] Perform the app upgrade on the current QA server and verify all is well.~
1. - [x] Allocate new server libojsqa2 QA server.
1. - [x] Copy/sftp the upgraded source code to the new QA server and verify all is well. 
1. - [x] Run upgrade script/migration on the existing existing database.
1. - [x] Re-register journals-qa.uc.edu to the new server
1. - [x] Bring site up and notify the Press for review. 

### journals.uc.edu
1. - [x] Create the *new* journals production server with upgraded OS (Dennis can get a head start on this while the QA app is being upgraded)
1. - [ ] Schedule, create change request, and notify stakeholders of downtime
1. - [ ] Back up the application and the database  
1. - [x] Perform the app upgrade on the current server and verify all is well.
1. - [ ] Re-register journals.uc.edu to the new server
1. - [x] Move the Isilon mount to the new server
1. - [ ] Package source code in github repo for deployment (merge changes from qa branch, etc).
1. - [ ] Copy/sftp the upgraded source code to the new server and verify all is well.  The app will use the existing database.
1. - [ ] Run upgrade script/migration.
1. - [ ] Bring site up and notify stakeholders. 

Items 3-9 would all be done in the same day to minimize production downtime.  If something goes wrong, we can quickly revert back to the old server and the backed-up app/database.

### journals-dev.uc.edu
Suggestion: can we drop the dedicated server for journals-dev.uc.edu and just run it on libappstest?  It’s a standard PHP app with no need for lots of storage.


