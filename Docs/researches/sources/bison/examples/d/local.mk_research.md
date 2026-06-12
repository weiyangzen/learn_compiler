# Research: sources/bison/examples/d/local.mk

## Purpose
This is the top-level Automake aggregator for the D examples. It publishes the D examples README and includes the `calc` and `simple` sub-fragments.

## Important APIs/Data Structures
The key structures are `ddir`, `dist_d_DATA`, and the `include` directives for `%D%/calc/local.mk` and `%D%/simple/local.mk`. As with the C and Java aggregators, inclusion is its main API.

## Control Flow
Control flow is declarative: once Automake reads this file, it adds the D README to distributed docs and then imports the subordinate build rules for the actual examples.

## Dependencies
It depends on the existence of the included fragments and on the parent examples infrastructure to pull this file in at all. No direct toolchain logic lives here.

## Integration Points
This file integrates the D example sub-suite into `sources/bison/examples/local.mk`. Without it, the parent build would not see the D examples or their tests.

## Risks
The primary risk is omission: adding a new D example directory without updating this aggregator silently leaves it out of the build and distribution. Since the file is tiny, path drift is more likely than algorithmic bugs.

## Test/Build Signals
Signals are the inclusion of both D sub-fragments and distribution of `%D%/README.md`. Test/build behavior for actual programs is wholly delegated to the included files.
