# Research: sources/bison/examples/c/local.mk

## Purpose
This is the top-level Automake aggregator for the C examples. It contributes the C examples' documentation directory and then includes one build fragment per example family.

## Important APIs/Data Structures
The important structures are the directory variables `cdir` and `dist_c_DATA`, plus the `include` directives for `bistromathic`, `calc`, `glr`, `lexcalc`, `mfcalc`, `pushcalc`, `reccalc`, and `rpcalc`. Those includes are the real composition mechanism for the C example suite.

## Control Flow
Control flow is declarative: once included, this fragment publishes the C examples' README and recursively imports each subordinate `local.mk`, letting those fragments register programs, tests, generated sources, and cleanup rules.

## Dependencies
It depends on Automake's `%D%` substitution and on every included sub-fragment existing with compatible variable naming. It also depends on the project-wide examples infrastructure established in `sources/bison/examples/local.mk`.

## Integration Points
This file is the integration node that turns the individual C example build fragments into one coherent sub-suite. Without it, the parent examples build would not pull in the C examples at all.

## Risks
The risk here is mostly omission: adding a new C example directory without adding an `include` line silently leaves it out of the build. Because the file itself contains no conditionals, mistakes surface only through missing programs or tests elsewhere.

## Test/Build Signals
Signals are the inclusion of all eight sub-fragments and distribution of `%D%/README.md`. The parent examples build will only see C example targets that are transitively imported through this file.
