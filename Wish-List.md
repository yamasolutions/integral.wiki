List of features & work which would be great to implement into Integral. If you're looking to contribute look no further!

## Frontend

* Ability to select a template for the blog through either an initialiser or settings
* Add copy of message to email auto reply template

## Backend

* Toast notifications are dismissible & do not block main header
* Admin - Ability View & undelete soft-deleted items
* Settings validation - Ability to validate particular settings i.e. Has to be an integer above 0 or has to be a published page
* Users - Ability to resend invite
* Users - Users can reset their own password and/or managers can resent user passwords
* Active User listing (x users online, user was online 5 days ago..)
* Commenting
  - Comment on records & activities
  - Tag users in comments who will then receive a notification
* Liking - Ability to like activities & comments
* User Notifications improvements
  - Email
  - Push notifications
* Messaging - Users can message other users
* UI - Styling should be improved to better represent designs
* UI - Font awesome icons should be replaced with the thinner icons from design
* UI - Grids should work with mobile
* Improved image management (Direct to AWS, file naming, multiple uploads)
* Fallback initial avatars - https://github.com/loopj/initials-avatar
* Editor
  - Block editor
  - WYSIWYG - Improve image management - Better UI with images linked to Integral Images
  - WYSIWYG - Management of adding & removing Integral Widgets
  - WYSIWYG - Grid management

## Performance

* Editor - Remove obstructive JS
* Editor - Assets should go through asset pipeline
* List Rendering - Causing n+1 queries when a list has multiple ListItem Object records

## Technical Debt

* Editor - Reduce pre-compilation time by only compiling what is needed
* Move list models into subfolder
* Tidy up implementation and create full specs for ListRenderer & ListItemRenderer
* Add specs for frontend controllers
* Tidy up configuration implementation
* Raise coverage too 99%+
* All TODOs :)

## Misc

* Minimise steps for installation - Generator should add the seeds and routes, should also automatically pull in and setup database

**_*Don't see something you think should be on the wish list? Get in touch, or even better - create a PR!*_**