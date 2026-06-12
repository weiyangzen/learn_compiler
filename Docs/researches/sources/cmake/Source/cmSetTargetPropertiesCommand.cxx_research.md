# Research: sources/cmake/Source/cmSetTargetPropertiesCommand.cxx

## Purpose
Implements `set_target_properties()`, applying property/value pairs to one or more concrete targets.

## Important APIs/data structures
The command uses `cmStringRange` to iterate over target names before the `PROPERTIES` marker and `cmTarget::SetProperty`/`CheckProperty` for the actual mutation.

## Control flow
The function validates minimum argument count, locates `PROPERTIES`, checks for balanced property/value pairs, and then iterates each named target. Alias targets and symbolic targets are rejected. For each real target, the command applies every property pair and immediately calls `CheckProperty`.

## Dependencies
Uses `cmExecutionStatus`, `cmMakefile`, `cmTarget`, and `cmStringAlgorithms`.

## Integration points
This is the target-specific sibling of generic property-setting logic, but it is implemented independently rather than routed through `cmSetPropertyCommand`.

## Risks
The command stops on the first missing/invalid target, so partial updates are possible when multiple targets are supplied. Property validation is delegated to `cmTarget::CheckProperty`, which concentrates downstream semantics outside this file.

## Test/build signals
Useful checks are missing `PROPERTIES`, odd property counts, alias/symbolic target rejection, and multi-target application order.
