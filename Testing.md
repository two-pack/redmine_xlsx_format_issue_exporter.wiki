# Manual testing

## Scenario

### Plugin Infomation
 1.  Login with **admin**.
 2.  Show **Administration - Plugins** and check the version.

### Issues page
 1.  Login with **jsmith**.
 2.  Show **Issues** page of eCookbook project.
 3.  Click **XLSX link**.
 4.  Click **Export button** and check to success exporting.
 5.  Click a link of issue number on exported file and check to open that issue on browser.
 6.  Change **Status** to **closed**.
 7.  Click **XLSX link**.
 8.  Select **All columns, Description, Last notes**, and click **Export button**.  
     After that, Check to success exporting.

### Spent time page
 1.  Login with **jsmith**.
 2.  Show **Spent time** page of eCookbook project.  
     Then already **Details tab** is selected.
 3.  Click **XLSX link**.
 4.  Click **Export button** and check to success exporting.
 5.  Add **User** filter of **Redmine Admin**.
 6.  Click **XLSX link**.
 7.  Select **All columns**, and click **Export button**.  
     After that, Check to success exporting.
 8.  Select **Report tab** and add **Project**.
 9.  Click **XLSX link** and check to success exporting.

 ### Users page
  1.  Login with **jsmith**.
  2.  Check **NOT** to be able to access **(redmine url)/users.xlsx** by direct url.
  3.  Login with **admin**.
  4.  Show **Administration - Users**.
  5.  Click **XLSX link** and check to success exporting.
  6.  Change **Status** to **locked**.
  7.  Click **XLSX link** and check to success exporting.

 ### Projects page
  1.  Login with **jsmith**.
  4.  Show **Projects**.
  5.  Click **Options - List** and click **Apply**.
  5.  Click **XLSX link** and check to success exporting.
  6.  Sort by **Name**.
  6.  Click **XLSX link**.
  7.  Select **All columns**, and click **Export button**.  
      After that, Check to success exporting.

 ## Translations
   * with setting of Japanese.
