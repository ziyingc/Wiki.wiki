First of all, the language for behavior task scripts is inherited from MPC language, which
is used for commercial behavioral experimental set-up from Med Associate. Composed of finite
state machines, a typical behavior task script for Open Behavior Box is very similar to codes for
Med Associate's products except for that we cancel the state machines in code for calculation of
interval between dierent behaviors and the clock used for timing each behavior. We integrate
the recording of the occurrences of behaviors into the client application and the recording are
used for data analysis according to the need afterwards. For a single task script, the core
is a nite state machine with dened states and triggers. Besides, a script also includes the
assignment of I/O ports to be applied and two-state-machine timer which defines the duration
of the task as a script example shown below.
![](https://raw.githubusercontent.com/ziyingc/Wiki/master/wiki_resource/Exampleoftaskscript.png)