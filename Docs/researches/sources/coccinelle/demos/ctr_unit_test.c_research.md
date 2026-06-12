# Research: sources/coccinelle/demos/ctr_unit_test.c

## Purpose
Captures grouped `UnitTestEntry` and `Method*` patterns for demos that gather related test-like calls.

## Important APIs/Data Structures
functions/call targets: `classA`, `UnitTestEntry`, `MethodA1`, `MethodA2`, `MethodA3`, `MethodA4`, `classB`, `MethodB1`, `MethodB2`, `MethodB3`. 

## Control Flow
The visible control flow is intentionally useful to semantic matching: `if` x10.

## Dependencies
Most demos tolerate unresolved identifiers because Coccinelle often consumes them as parser or matcher inputs rather than as fully linked executables.

## Integration Points
These demo files are external workloads for showcasing semantic-patch behavior. They are not core implementation modules but they are valuable as realistic or minimal examples that exercise parsing and matching rules.

## Risks
Demo files are narrow by design. They can miss surrounding-program effects, and older borrowed workloads may also reflect historical APIs that no longer mirror modern codebases.

## Test/Build Signals
The useful signal is whether the intended parser or semantic-patch demo produces stable matches or transformations on this input.
