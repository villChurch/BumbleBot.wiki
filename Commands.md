Commands here
# Character Commands
## Character Creation
If you have never used Bumblebot game before you will need to create a character.
This can be done by typing `g?create` or running the following slash command `/create`

## Character Profile
Once you have created a character you can view your profile. This will show stats like your level, credits, herd size, etc
<img width="486" alt="image" src="https://user-images.githubusercontent.com/50263351/200672123-dd2f72e6-9f23-4911-9890-7710eee9eaf6.png">

This can be done by typing `g?profile` or running the following slash command `/profile`

# Goat Commands
## Handling a Goat
By handling a goat the goat will gain experience from your server activity but this comes at a price. Handled goats have a risk of dieing unless they are a Special Variation.
This can be done by running the following slash command `/handle {id_of_goat_to_handle}`

## Selling a Goat
You can sell a goat at anytime. The price you get for the goat will depend on it's level and wether it is being sold from your shelter.
This can be done by running the following slash command `/goat sell {id_of_goat_to_sell}`

## Display your Goats
Once you have some goats you can see your herd at anytime.
This can be done by running the following slash command `/goat show`

You can also show your Goats in an ordered style by running the following `/goat ordered {option}` where the option is how you want them ordered.

## Rename a Goat
Once you have some Goats you may want to name them. All goats come with a default name but this can changed at anytime.
This can be done by running the following slash command `/goat rename {id_of_goat} {new_name}`

# Milk Commands
## Milk your Goats
Once a day you will be able to milk your adult goats. Milk collected from your goats can then be sold for credits or used to create cheese.
Milk production is dependant on a goats level and can be boosted by a number of things (adding goats to pasture, purchasing boosts from the store, using perk points).
Milking your goats can be done by running the following command `g?milk`
Currently there is no expiry on milk.

## Sell your milk
Selling your milk is a great way to get credits to build up your farm.
This can be done by running the following command `g?milk sell`

**Note** this will sell all of your milk, there is currently no option to sell part of your milk.

# Pasture Commands
Goats can be placed in pasture to give them a boost in milk production.

## Adding Goats to Pasture
Goats can be added to Pasture individually or in a group.
### Individual Goats
Individual goats can be add to your pasture (providing there is space) by running the following command `g?pasture add {id_of_goat}`.
### As a group
To save time you can add your best group of goats (ones with the highest level) into the pasture.
This can be done by running the following command `g?pasture add best`

## Removing Goats from a Pasture
Goats can be removed from a pasture individually or in a group.
### Individual Goats
Individual goats can be removed from your pasture by running the following command `g?pasture remove {id_of_goat}`.
### As a group
To save time you can remove all of your goats from your pasture at once.
This can be done by running the following command `g?pasture remove all`.

## Show Goats in your Pasture
You can show what Goats are currently in your Pasture by running the following command `g?pasture show`.