Welcome to the documentation space for the Simulated Rope Spline Component plug-in for Unreal Engine 4

The plug-in can be purchased on the [Unreal Engine Marketplace](https://www.unrealengine.com/marketplace/simulated-rope-spline-component).

# Getting Started
After installing and activating the plug-in for your project, you can now create Rope Actors and Components. To create a rope actor, search for "Rope Actor" in the Modes -> Place panel:

![](https://github.com/weredoinggreat/rope-component-documentation/raw/master/rope_actor.PNG)

Drag this into the scene in order to create a simple two-point rope that can be extended just like the standard [Spline Component](https://docs.unrealengine.com/en-us/Engine/BlueprintSplines/HowTo/EditSplineComponentInEditor).

Ropes can also be created by simply attaching a Rope Component to any Actor.

## Properties
The generated mesh of the rope can be tweaked in the Rope properties panel:

![](https://github.com/weredoinggreat/rope-component-documentation/raw/master/rope-properties.PNG)

Typically, the number of sides on the rope can be kept low, while the segment count can be tweaked to smooth the rope out and make it curve more along the spline.

### Creating a Static Mesh from a Rope

Once the rope component is selected in the actor tree, we can click 'Create StaticMesh' in order to export a .uasset that can be placed in the level just like any object. This might come in handy for more advanced rope creation, ridding the (fairly minimal) performance overhead of regenerating the rope at level load time. 

Remember to keep the original Rope Component in the scene if you want to make further changes to the rope after creating the static mesh!

# Simulating Physics
By ticking 'Simulate Physics' on the rope component, as with other physicalized actors, we can make the rope update in real-time and interact with the world.

This effect can be tweaked under the "Rope Physics" section:

![](https://github.com/weredoinggreat/rope-component-documentation/raw/master/rope-physics.PNG)

Keep in mind that the constraints are fully locked by default, you'll need to change the Twist (horizontal sway) and Cone Swing 2 (vertical sway) in order to make the rope swing around. The Swing 1 Motion controls roll, and is typically not used for ropes.

Damping of the constraints is extremely useful to tweak, as constraints in the engine can very easily start a chain reaction. A higher damping prevents this.

## Detaching the Rope
The Attach Start and Attach End boolean properties can be unticked in order to fully physicalize the rope, instead of the end points being statically attached to thin air.

## Attaching to other Actors
The start and end points of the rope can also be attached to other actors, moving about with other physicalized actors. Please note that this functionality is experimental, and currently prone to errors.

# Cutting the Rope
The Rope Component has a 'Cut' function exposed in both C++ and Blueprint. This can be called together with the 'Hit Item' from dynamic collision results (for example from an On Component Hit node), in order to cut the rope at that point. The rope can be cut into a very large amount of pieces, however it might make sense to restrict this from the code side to limit the number of drawn rope pieces.

# Known Issues

* It is not possible to set the material directly in the inspector.

A pull request has been submitted to Epic [here](https://github.com/EpicGames/UnrealEngine/pull/5181), and is necessary for us to fix the issue. As a workaround, use the SetMaterial node in your Blueprint's construction script.