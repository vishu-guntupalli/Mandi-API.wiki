# Profile API

### 1. Save User : This API is used to save User Profile.
     
       URL: /profile/save
       Method: POST
       Body: {
                 "firstName" : "Jack",
                 "lastName"  : "Visu",
                 "sex" : "M",
                 "userId" : "osho123"
                 "addresses" : [
                                 {
                                   "addressLine1" : "123 some street",
                                   "addressLine2" : "123 some street",
                                   "city" : "Bowling green",
                                   "state" : "KY",
                                   "zipCode" : "42101",
                                   "type" : "HOME"
                                  }
                                ]
             }  

       Response: 


### 2. Find User : This API is used to fetch User Profile.
     
       URL: /profile/osho123
       Method: GET
       Response: {
                 "firstName" : "Jack",
                 "lastName"  : "Visu",
                 "sex" : "M",
                 "userId" : "osho123"
                 "addresses" : [
                                 {
                                   "addressLine1" : "123 some street",
                                   "addressLine2" : "123 some street",
                                   "city" : "Bowling green",
                                   "state" : "KY",
                                   "zipCode" : "42101",
                                   "type" : "HOME"
                                  }
                                ]
             }  

### 3. Delete User : This API is used to delete a User Profile.
     
       URL: /profile/osho123
       Method: DELETE
       Response: {
                 "firstName" : "Jack",
                 "lastName"  : "Visu",
                 "sex" : "M",
                 "userId" : "osho123"
                 "addresses" : [
                                 {
                                   "addressLine1" : "123 some street",
                                   "addressLine2" : "123 some street",
                                   "city" : "Bowling green",
                                   "state" : "KY",
                                   "zipCode" : "42101",
                                   "type" : "HOME"
                                  }
                                ]
             }  
 