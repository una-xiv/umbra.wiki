# Umbra 2.1.2

## New additions

- Added two opions to the Appearance tab that allows you to toggle shadows and enforce floating style for widget popups. These are especially interesting if you're using a transparent toolbar.
- Added a "Mode" option to the Custom Button widget that allows you to switch between a _Command_ or a _Website URL_. The latter allows you to open websites using thse custom buttons.
- Added a "Plugin Menu" widget that lists your Dalamud Plugins (that have a config and main UI) so you no longer have to remember the chat commands or navigate to them using Dalamud's plugin installer window. Note that only plugins that use the new style of registering their config & main UI's with Dalamud are listed here.
- Added a "Custom Menu" widget. Yes, you're reading that right. You can now have custom menu's with a maximum of 16 items. The options are similar to that of the Custom Button widget, with the addition of using items.
- Added an option to the "Inventory Space Indicator" which allows you to swich the source inventory (regular inventory or saddlebags) with an additional option to choose the premium variant in case you have that.

## Fixes & Improvements

- The Durability & Spiritbond widget will now show durabilities over 100% in case of using Dark Matter when repairing gear.
- Combined world marker icons (when two or more markers are too close too each other) we're sometimes swapping their icons around every so often. This has now been stabilized.
- The "Inventory Space Indicator" now shows "occupied space / total space" instead of "free space / total space", to be more in line with how the game presents these values to you.
- Fixed memory consumption by implementing a deterministic ID generation system for Umbra's drawing elements. (You shouldn't really notice this)

***

# Umbra 2.1.1

## New additions

- Added a chat command `/umbra-toolbar-profile` that allows you to quickly swap to another toolbar profile. You can use these in macros that also switch your HUD layout for the complete experience :partying_face: 
- Added a "Discord" button to the settings window so people can easily find this server for support.
- The walking indicator is now clickable to toggle between walking and running. An option has been added to this widget to make it permanently visible.

## Fixes & Improvements

- Fixed the settings window opening on startup.

***

# Umbra 2.1.0

## Toolbar Profiles

You can now store presets of your widget arrangements and configurations. These presets can be tied to specific jobs, allowing you to have customized bars depending on your current job.

## Better plugin support

Umbra now automatically reloads itself when a custom plugin has been changed. This is extremely helpful when developing a custom plugin as it doesn't require you to manually restart Umbra anymore. 

### Known issues:

- The settings window opens on startup.
- Having multi-monitor support enabled may cause graphical issues.