# Welcome to the MakeyMakey wiki!

For Launch of the #Team-MakeyMakey effort:
Held a team meeting on 2-21-20 with Joanne, Doug, Anne
Attempted to record the live meeting, but host's audio was captured
Reviewed functionality of MakeyMakey & & WASDiFig extension board
Reviewed the vision for the #Team-MakeyMakey:

# Stage 1: MakeyMakey Setup and Testing App
Build a cross platform app for setup and testing of the Makey Makey
Initial build is desktop only (MakeyMakey is USB device): Mac/Win/Linux
Request team & other cohort members to test the desktop and provide feedback 
	 in the #Team-MakeyMakey slack channel

KNOWN ISSUE: One of the default 'keys' the Makey Makey uses is a 'click.'

When sending this signal by a connected Makey Makey the functions work as expected. 

However, during direct interaction with a mouse, any click sent to the arrow buttons or space button will ALSO register as a click, so that interaction is triggered as well.

## Setup and testing with MakeyMakey board:

### Setup the Makey Makey
1. Plug the board in via USB
2. Each of the lights should cycle on then off
3. The red power light on the back of the board remains lit

### Testing the MakeyMakey Software
1. Download the 'MakeyMakey' app from the [GitHub Page](https://github.com/xapicohort/MakeyMakey/tree/master/Makey%20Makey%20Stage1):
https://github.com/xapicohort/MakeyMakey/tree/master/Makey%20Makey%20Stage1
2. Launch the 'MakeyMakey' app (exe, app, or tz for linux?)
3. Click each of the buttons:
RESULTS The app should respond with each button hilting, a sound, then the button return to normal.
4. Connect the MakeyMakey board, use the alligator clips for each button and the Earth / Ground bar
5. Tap the ground lead to one of the buttons on the board, or to the connected lead
6. The Green light should light up on the MakeyMakey board, AND the button should flash, a beep be heard 
NOTE: This is the SAME result as #3 above.

If each of these steps is successful, the MakeyMakey board is operating correctly and ready for your project.

If you have no light flash, no button halite on the screen, o no click: 
* check your connections to the MakeyMakey board.
* check that the red light is lit on the back.
* check the USB cable is securely fastened to the computer, and the other end connected to the MakeyMakey board

# Stage 2:  Makey Makey (alpha) Prototype Response Board 

_Based on the 'Cash Register' Blog Entry_

["Cashing In" on Design Thinking: An Epic Collaboration Project](https://makeymakey.com/blogs/blog/cashing-in-on-design-thinking-an-epic-collaboration-project)

From the MakeyMakey blog: "We love the innovative ways that students and educators use Makey Makey to create assistive technology! In fact, we are working on making a page to feature "accessibility" projects. This post is the perfect start if you are interested in this topic! If you don't want to miss out on project ideas..."

KNOWN LIMITATION: 
The Alpha Prototype Response Board is based on the 'cash register' blog entry. This board, via the MakeyMakey, will send 'events' as fast as the computer and MakeyMakey can generate them, **for as long as the contacts are held.** This is extremely **noisy,** as it will generate multiple statements in the LRS for what should be a single event. We're researching a Stage 5 solution.

# Stage 3: (LRP) Learning Record Provider
Build a cross platform & multiple device LRP app for xAPI 
	 (multiple platforms include Mac, Windows, Linux desktops 
	  as well as iOS an android Tablets / Phones.)
Identify design and architecture strategy for rapid application development / reuse
This approach will allow stage 2 to serve as a prototype LiveCode app for further xAPI development without a dependency on MakeyMakey
## Planned steps:
* Publish Stage 3 Applications and Source
* Test and request feedback

## Stage #3 Applications created
1. 'browser - edit' - Validate LiveCode 6.7.0 demo project for JavaScript in Browser Widget
2. 'WebURLloader' - Validate Web Browser in LiveCode w Local Webserver
3. 'xAPI Wrapper - Joanne' - Inital LRS with Joanne's xAPI Wrapper Statements

# Stage 4: Integration
Integrate Makey Makey app from Stage 1 with LRP app from Stage 2
Publish Stage 3 Applications and Source Test and request feedback one testing from remote users is enabled.

* 'xAPI Wrapper - Bduck v2-1x' has been updated from Stage 3 version
* The url updated to modified version of HTML, CSS, JavaScript libraries for xAPI Wrapper 
* Now sends statements to Bduck's ScormCloud account.

# Stage 5:  Makey Makey (beta) Prototype Response Board - 

_Based on the 'Arcade Box' concept_

As a response to the Stage 3 results, and known limitation, we're procuring a pre-made set of components using arcade parts via Amazon and eBay. This will allow us to construct a joystick and multi-button Response Board, but the buttons (we have tested) and joystick (also tested) will send a single statement per contact (press of button or movement of joystick), this relieves a **major concern of the alpha / ping pong ball response board.**

# Initial Project Plans:
## Reviewed the current version of the Stage 1 app:
* OPERATION: Each of the standard connections for the classic Makey Makey board (as opposed to Makey Makey GO) is mapped as keyboard input and detected via a series of IF statements. LiveCode recognizes the space bar and MouseUp (click) as distinct actions and sends messages to match: 'theKey is space' or MouseUp.

* The arrow keys are handled differently, any arrowKey triggers an arrowKey message with a parameter stored as theArrow. The code tests via a if, else if, and else logical group to determine which arrowkey was pressed: Up, Down, Left or Right. Once the if statements are complete, there is an else to pass the arrowKey, for other code to execute (if needed) and after the if there are statements that trigger no matter which arrow was pressed.

Regardless of which interaction is used, the basic premise is that an interaction will:

* Cause a beep sound, the mouseUp beeps twice -- audio feedback is provided
* Set the hilite of the related button to true -- visual feedback is provided
* We will wait 1/2 second for the visual feedback, then continue
* ALL hilited objects are reset.

Reviewed the LiveCode development environment:
* Features openSource edition: LiveCode.org vs Commercial LiveCode.com
* Reviewed stage 1 app as 47 lines of code
* ReadMe added to GitHub

Mac / Win / Linux Applications were uploaded to gitHub:
* https://github.com/xapicohort/MakeyMakey
* Source Code was uploaded to GitHub

Requested other visions from attendees and encouraged participation:
C* ommunications board for special needs as input via MakeyMakey
* App for disabled, similar to communications board 
* Consider use case as alternative for clickers

Decided ongoing meeting times: 
* 3pm Thursdays (directly following the xAPI cohort)
* 3pm Fridays (EST) will also be online as a work session
* 3PM Tuesdays (EST) will also be used as online work / review session until end of xAPI Cohort