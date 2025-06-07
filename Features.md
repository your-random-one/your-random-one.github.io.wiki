# SQBG Features

Here are some features in Squishy Button Game:
## Pet button
The button with a cat face (:3) has many states, and those states have actions behind them.
- Normal **:3** (Idle state.)
- Happy **:D** (Active when clicked. Lengthens time to Sad.)
- Sad **:(** (When not clicked for a bit, this state is reached. Nothing happens (yet?))
- Hungry **:s** (After reaching this state from time, will decrement number in a few seconds.)
- Curious **:o** (When buttons are clicked for a bit, this state in active. The last button clicked is clicked again.)
- Mischievous **>:3** (When curiosity is reached a few times, all of your buttons are disabled, proceeding to click random ones.)

## Data
The **Export** button starts a download for a compressed .qsf (Quick Squish File) save.

Upon clicking **Import**, you must choose your save file to import. The game decompresses and loads the save.

**Reset.** This operation clears all data, but does not refresh the page. Upon refresh, the data is gone.