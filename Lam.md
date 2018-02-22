This section documents the Lam module. This module includes classes for modelling glulam objects on top of standard RhinoCommon curve types. This section is a work-in-progress.

## Glulam
* [Creating Glulam objects from curves](https://github.com/tsvilans/tas/wiki/Lam/_edit#creating-glulam-objects-from-curves)
* [Delam component](https://github.com/tsvilans/tas/wiki/Lam/_edit#delam-component)
* [Casting Glulam objects to other types](https://github.com/tsvilans/tas/wiki/Lam/_edit#casting-glulam-objects-to-other-types)

## Assembly
* What are Assembly objects
* Composing Assembly objects

## Workpiece
* What are Workpiece objects
* Feature objects

***
# Glulam
## Creating Glulam objects from curves
The type of Glulam object to be created is automatically inferred from the type of input guide curve. This prevents mis-matches between glulam types and input curves. A linear curve will produce a StraightGlulam object. A planar curve will produce a SingleCurvedGlulam object. A free-form curve will produce a DoubleCurvedGlulam object.

![Glulam from curve](https://github.com/tsvilans/tas/blob/master/doc/img/glulam_rhino_curve_type.png)

***

## Delam component
The Delam component allows you to extract specific properties from a Glulam object by inputting a list of string keys. Internally, this simply queries a dictionary and outputs the results as a DataTree, with a branch for every input key.

![Glulam delaminating](https://github.com/tsvilans/tas/blob/master/doc/img/glulam_rhino_delam_component.png)

***

## Casting Glulam objects to other types
Glulam objects can be implicitly cast to common Rhino geometry types such as Mesh, Brep, or Curve. Casting to a Curve will simply return the Glulam's centreline or guide-curve. Casting to Mesh will call its CreateBoundingMesh() function and, similarly, casting to Brep will call its CreateBoundingBrep() function.

![Glulam casting](https://github.com/tsvilans/tas/blob/master/doc/img/glulam_rhino_casting.png)

# Assembly
## What are Assembly objects
## Composing Assembly objects

# Workpiece
## What are Workpiece objects
## Feature objects