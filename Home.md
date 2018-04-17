Welcome to the JavaChallenge wiki!

**Changes made in the code are mentioned as below.**

There were few compile errors which were taken care by 
1. Added getters/setters in 
     * com.db.awmd.challenge.domain.Account.java
     and 
     * com.db.awmd.challenge.service.AccountsService.java

2. Added logger in 
     * com.db.awmd.challenge.service.EmailNotificationService.java  
      and   
     * com.db.awmd.challenge.web.AccountsController.java

added private final Logger log = LoggerFactory.getLogger(EmailNotificationService.class);
added private final Logger log = LoggerFactory.getLogger(AccountsController.class);

3. Imported the required interface and class
     * import org.slf4j.Logger;
     * import org.slf4j.LoggerFactory;

--------------------------------------
**Now I have made the changes to complete the money transfer functionality.**

1. Added APINames for generic name of the service path under com.db.awmd.utilpackage.

2. Added method updateAccount in AccountsController.java

3. Added method updateAccountRepository in AccountsService.java 

4. Added method updateAccount in interface AccountsRepository.java

5. Added method updateAccount and transfer in AccountsRepositoryInMemory.java
-----------------------------------------
**Conclusion:**
Added the functionality to transfer money between accounts, with the provided details like accountFromId, accountToId, amount.
Taken care of 
* The amount should be positive,
* Once the amount is succesfully transfered, notification is being sent to both the account holders.



