This page will cover all of the information related to our Milestone 2 release. 

### Milestone Goals
This milestone placed more of an emphasis wrapping up existing user stories, enforcing better coding practices, adding tests, creating a proper system for continuous integration, and finally finishing off new features that were requested by the client. By establishing a solid foundation for the application in the first milestone, we were able to immediately dig into the aforementioned details without issue. Because there had been less of of a focus on testing in the first milestone, there was a good amount of regression testing that needed to be done with both the templates and views, as well as the logic behind the dorm and band assignment algorithms. Building on this, we'd be building these new tests into a continuous integration system to help make that process of unit and regression testing even easier. 

### Development Abstract
The second iteration was primarily focused on enhancing the methodology that had been outlined by Pilone and Miles and then integrated into our first milestone. The system of working with with the client, building out user stories, estimating with planning poker, and then adding tasks as necessary, still continued to work for us as we progressed through the iteration. The difference with this iteration was that there was an emphasis placed on refactoring, testing, making use of continuous integration, and a general push towards better coding practices throughout the application development lifecycle. The team was already accustomed to the contribution process and were able to work with both separate branches and entirely separate forks to help delineate between separate user stories and their respective work. 

### User Stories
- [US1](https://trello.com/c/wez3X7IE/22-us1-deny-member-application-because-of-a-failed-payment-2-days) - Deny member application because of a failed payment
- [US2](https://trello.com/c/0QmSMeJH/23-us3-deny-member-application-because-of-lack-of-paperwork-2-days) - Deny member application because of lack of paperwork
- [US5](https://trello.com/c/loVyro6e/25-us5-rank-members-from-best-to-worst-based-on-their-chosen-talent-2-days) - Rank members from best to worst based on their chosen talent
- [US11](https://trello.com/c/YfRMJudS/14-us11-make-note-of-whether-or-not-members-brought-the-appropriate-forms-3-days) - Make note of whether or not members brought the appropriate forms
- [US24](https://trello.com/c/nvqfEmTz/11-us24-ensure-that-children-chosen-to-be-paired-are-covered-during-processing-10-days) - Ensure that children chosen to be paired are covered during processing
- [US30](https://trello.com/c/BI10M26W/34-us30-implement-an-age-limit-when-adding-or-editing-members-3-days) - Implement an age limit when adding or editing members
- [US31](https://trello.com/c/Q3KgMkfw/35-us31-prevent-applications-from-being-entered-outside-of-a-prescribed-window-of-time-5-days) - Prevent applications from being entered outside of a prescribed window of time
- [US32](https://trello.com/c/8g5W2ez3/36-us32-rank-members-by-how-proficient-they-are-with-their-chosen-instrument-5-days) - Rank members by how proficient they are with their chosen instrument
- [US33](https://trello.com/c/bHCRturQ/37-us33-create-system-for-continuous-integration-10-days) - Create system for continuous integration
- [US34](https://trello.com/c/qYdIKQUs/38-us34-offer-the-option-to-randomize-results-when-assigning-members-to-dorms-3-days) - Offer the option to randomize results when assigning members to dorms
- [US35](https://trello.com/c/p19PciG7/39-us35-offer-the-option-to-randomize-results-when-assigning-members-to-bands-3-days) - Offer the option to randomize results when assigning members to bands
- [US36](https://trello.com/c/yOdqsqCp/40-us36-organize-camp-members-by-camp-session-and-allow-switching-between-sessions-5-days) - Organize camp members by camp session and allow switching between sessions
- [US37](https://trello.com/c/4ugr6Vqy/41-us37-add-basic-form-validation-for-new-and-edit-member-forms-3-days) - Add basic form validation to new and edit member forms
- [US38](https://trello.com/c/2KM6F2x9/42-us38-prevent-applications-from-being-checked-in-without-the-appropriate-forms-and-items-3-days) - Prevent applications from being checked in without the appropriate forms and items
- [US40](https://trello.com/c/Tucat6s7/44-us40-add-phone-number-for-camp-members-for-further-contact-1-day) - Add phone number for camp members for further contact

### Estimations
- [US1](https://trello.com/c/wez3X7IE/22-us1-deny-member-application-because-of-a-failed-payment-2-days) - Estimated time of 2 days
- [US2](https://trello.com/c/0QmSMeJH/23-us3-deny-member-application-because-of-lack-of-paperwork-2-days) - Estimated time of 2 days
- [US5](https://trello.com/c/loVyro6e/25-us5-rank-members-from-best-to-worst-based-on-their-chosen-talent-2-days) - Estimated time of 2 days
- [US11](https://trello.com/c/YfRMJudS/14-us11-make-note-of-whether-or-not-members-brought-the-appropriate-forms-3-days) - Estimated time of 3 days
- [US24](https://trello.com/c/nvqfEmTz/11-us24-ensure-that-children-chosen-to-be-paired-are-covered-during-processing-10-days) - Estimated time of 10 days
- [US30](https://trello.com/c/BI10M26W/34-us30-implement-an-age-limit-when-adding-or-editing-members-3-days) - Estimated time of 3 days
- [US31](https://trello.com/c/Q3KgMkfw/35-us31-prevent-applications-from-being-entered-outside-of-a-prescribed-window-of-time-5-days) - Estimated time of 5 days
- [US32](https://trello.com/c/8g5W2ez3/36-us32-rank-members-by-how-proficient-they-are-with-their-chosen-instrument-5-days) - Estimated time of 5 days
- [US33](https://trello.com/c/bHCRturQ/37-us33-create-system-for-continuous-integration-10-days) - Estimated time of 10 days
- [US34](https://trello.com/c/qYdIKQUs/38-us34-offer-the-option-to-randomize-results-when-assigning-members-to-dorms-3-days) - Estimated time of 3 days
- [US35](https://trello.com/c/p19PciG7/39-us35-offer-the-option-to-randomize-results-when-assigning-members-to-bands-3-days) - Estimated time of 3 days
- [US36](https://trello.com/c/yOdqsqCp/40-us36-organize-camp-members-by-camp-session-and-allow-switching-between-sessions-5-days) - Estimated time of 5 days
- [US37](https://trello.com/c/4ugr6Vqy/41-us37-add-basic-form-validation-for-new-and-edit-member-forms-3-days) - Estimated time of 3 days
- [US38](https://trello.com/c/2KM6F2x9/42-us38-prevent-applications-from-being-checked-in-without-the-appropriate-forms-and-items-3-days) - Estimated time of 3 days
- [US40](https://trello.com/c/Tucat6s7/44-us40-add-phone-number-for-camp-members-for-further-contact-1-day) - Estimated time of 1 day

### Velocity
> Note: This was based on what we had estimated out for the entire project. Milestone 2 encompasses all of what we were able to deliver in that second iteration. 
- Total estimated development time was increased by 20 days
- **84** days from beginning of project to final deadline
- Removing weekends yields a total pool of **60** working days
- With a velocity of **0.3**, each team member can contribute **18** working days each
- The total number of days for **4** team members would be **72**, yielding a deficit of **13** working days

### Burndown
![image](https://user-images.githubusercontent.com/6888561/33616667-6672cf3e-d992-11e7-9f98-19474213aafa.png)

### Results
The second milestone ran into issues regarding refactoring, testing, and tying everything together via the system for continuous integration. Because of these problems, the development cycle slowed by a fair amount. Not all of the features that were originally outlined were delivered, but the base functionality was solid and other features were added to help cover additional requirements from the client. Overall, the algorithms for assigning bands and dorms were improved, the code was better structured, tests were created, a system of continuous integration was established, and overall the team helped to create a better development pipeline throughout the iteration. 

### Issues
- Writing or re-writing test cases created a great deal of difficulty when working with regression testing
- Continuous integration systems were a bit of a struggle to configure initially, but one of the easiest to get started was chosen ([Travis-CI](https://travis-ci.org/))
- Refactoring code introduced a great deal of bugs that slowed down the development of new features