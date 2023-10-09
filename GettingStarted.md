# Getting Started

## Preface

There are a few things to keep in mind regarding the compatibility of your league with this application (and SMB Explorer). The following are supported:

- The built-in Super Mega League franchises
- Custom Leagues with a Conference-Division structure

As of right now, neither application supports custom leagues that are not in this format, such as those that are simply teams in conferences without divisions. This is something that I plan to add support for in the future, but for now, this is the only supported format.

## Your First Franchise

The first step upon launching the app is to create a new franchise. A franchise in the context of this app is more flexible than how it is in the game. See the [FAQ](FAQ#how-does-a-franchise-differ-in-this-app-from-smb4) for more information.

Simply click `New Franchise`, give the franchise a name, create it, select it from the list of franchises, and click the `Load` button.

[[/images/franchise_create_1.png|Creating a new franchise]]
[[/images/franchise_create_2.png|New franchise created]]

> This does mean that the app has support for multiple different franchises, meaning you could have one for your custom league and another for your built-in Super Mega League, etc.

## Importing Data

All of the screens will be disabled except for `Import Season Data` on the left sidebar. Click on that, and you will be on the import page.

[[/images/home_screen.png|Home screen with no data imported]]

From here, you will be prompted to 
1. Select a Season to apply the data to. In this case, it will be the first season of your franchise. Click the `New Season` button at the top of the screen

[[/images/import_screen_1.png|Import Season Data screen with only a new season created]]

1. Select some files that correspond to files exported from SMB Explorer.

The files that are required are:

- Regular Season
  - Teams CSV
  - Overall Players CSV
  - Season Pitching CSV
  - Season Batting CSV
  - Season Schedule CSV
- Playoffs
  - Playoff Pitching CSV
  - Playoff Batting CSV
  - Playoff Schedule CSV

TODO: Image here from SMB Explorer --> the files that are required are the ones that are checked
https://gist.github.com/TT--/14260aef6c0e31fca5b37e7cb3c53020#adding-images-to-a-github-wiki-page

> The Regular Season vs Playoffs imports occur in two different steps, so you can import the regular season data, and then import the playoff data later.
>
> Similarly, the app does support importing Regular Season data for a season in progress, and then later re-importing the Regular Season data once the season has concluded (although I recommend waiting until the season has concluded to import the Regular Season data).

## Hall of Fame

## Season Awards