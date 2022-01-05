![Software Carpentry](http://software-carpentry.org/img/software-carpentry-banner.png)

Process for setting up a Software Carpentry workshop at NIST
(If any of this is incomplete or obsolete, please edit it!)

Timing is important -- rooms may need to be booked six months in advance. Two months ahead, start creating the web page and CLC registration in order to be able to advertise a month or so before the workshop with registration enabled.

1. Book a room at http://nistrooms.nist.gov

   Things to consider:

   * conference rooms near the Gaithersburg cafeteria are better for keeping breaks relatively short
   * least confusing if the workshop is in the same room for both days
   * novice/advanced tracks mean two rooms for two full days. **Book early!**

2. Line up instructors (may need to iterate with 1.)

   novice/advanced tracks mean three or four instructors minimum

3. Set up the workshop repository based on https://github.com/swcarpentry/workshop-template

   The following deviations from the template instructions must be made:

   * When importing the workshop-template repository, set the owner to the `usnistgov` organization on github. Choose a name for the repository of the form `YYYY-MM-DD-nist`, e.g., `2015-07-23-nist`.
      - Add the [SoftwareCarpentryInstructors team](https://github.com/orgs/usnistgov/teams/softwarecarpentryinstructors) (under the `usnistgov` organization) to the repository via Settings > Collaborators & teams
          * If necessary, request to join [SoftwareCarpentryInstructors](https://github.com/orgs/usnistgov/teams/softwarecarpentryinstructors) via the team page
      - Contact devops@nist.gov with any questions or concerns.
      - Per NIST policy, you must do your work in your repository's `nist-pages` branch (not in `gh-pages`) . 
          * After you import the repository, clone a local working copy and execute the following commands to rename the primary branch:
            ```
            git branch --move gh-pages nist-pages 
            git push origin nist-pages
            git branch --set-upstream-to=origin/nist-pages
            ```
          * In the GitHub interface, select the Settings tab, then Branches, and select `nist-pages` as the Default branch. A warning should appear. Accept this. Note: This is different from selecting the `nist-pages` branch in the Code view.
          * Delete the `gh-pages` branch in the GitHub repository by executing the command `git push origin :gh-pages` 
      - Edit the _config.yml file to replace the magic fields in `repository: <USERNAME>/<PROJECT>` with literals, e.g., `repository: usnistgov/YYYY-MM-DD-nist`
      - Push the content to the https://pages.nist.gov server by following the instructions at https://github.com/usnistgov/pages-root/wiki/Configuring-your-repo-for-publishing-on-pages.nist.gov .

        **Note:** NIST templates are forthcoming and may conflict with the SoftwareCarpentry templates.

        Your workshop webpage should appear at `https://pages.nist.gov/YYYY-MM-DD-nist`

      - Obtain permission from your OU Information Coordinator to host a web page

4. Registration is currently setup using Commerce Learning Center

   Go to the ServiceNow portal https://nist.service-now.com/self_service/, click the Human Resources under Services button, click the Add NIST training to CLC link and complete the form and submit. If needed, you can attach documents via the paper clip at the top right. Help is available from [Carolyn Holmes](mailto:carolyn.holmes@nist.gov) or [Gabrielle Sun](mailto:gabrielle.sun@nist.gov).

   Provide the following information, editing to suit your workshop (NOTE, alternate registration system may be considered for future workshops):

   * **Class Title**

     Software Carpentry

   * **Description**

     Software Carpentry's aim is to teach researchers basic computing concepts and skills so that they can get more done in less time, and with less pain. Our curriculum includes

     - Day 1 a.m.: Introduction to Unix shell.
     - Day 1 p.m.: Introduction to programming with Python.
     - Day 2 a.m.: Introduction to version control with git and GitHub .
     - Day 2 p.m.: Introduction to databases and SQL.

     More information can be found at https://pages.nist.gov/YYYY-MM-DD-nist.

   * **Date(s)**
   * **Start and End times**
   * **Location**
   * **Cost (if any)**

     No cost

   * **Registration close date (ex: 3 days prior to start)**

     1 day before is fine.

   * **Are you bringing a vendor in to run this class? If so, I'll need the SF182 a few week prior to start.**

     No vendor. NIST staff will be conducting the training.

   * **Maximum registration**

     40 people, with a wait-list

5. Advertise the course to people previously waitlisted
6. Advertise the course to appropriate staff

   See https://inet.nist.gov/pao/nist-wide-mail for information on posting to gstaff@nist.gov or bstaff@nist.gov.

7. Contact Software Carpentry admins to get survey set up. Use survey results to determine courses.
8. Arrange for loaner laptops.

   In MML, contact [Ann Leith](mailto:ann.leith@nist.gov) and Jeff Hoerl.