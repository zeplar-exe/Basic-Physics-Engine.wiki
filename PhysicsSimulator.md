# Physics Simulator

### Public Methods

`void Start()`

Begins simulating physics in the background.
***
`void StartWithVisuals()`

Begin physics simulation with a live window display.
***
`void Stop()`

Pause currently running physics simulation.
***
`void Step()`

Steps forward one physics update.
***
`void SetPhysicsStep(Milliseconds milliseconds)`

Adjust the current timestep
***
`ApplyGravitySettings(Gravity settings)`

Applies gravity settings to the simulation. Required in order to run.
***
`ApplyTimeSettings(Time settings)`

Applies time settings to the simulation. Required in order to run.
***

Example Usage (C#)
```c#
PhysicsSimulator simulator = new PhysicsSimulator();
            
simulator.SetPhysicsStep(new Milliseconds(10));
simulator.ApplyGravitySettings(Gravity.Earth());
simulator.ApplyTimeSettings(Time.Default());

simulator.StartWithVisuals()
```