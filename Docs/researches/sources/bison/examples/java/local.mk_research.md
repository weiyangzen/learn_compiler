# Research: sources/bison/examples/java/local.mk

## Purpose
This is the top-level Automake aggregator for Java examples. It publishes the Java examples README and includes the `calc` and `simple` sub-fragments.

## Important APIs/Data Structures
Its main structures are `javadir`, `dist_java_DATA`, and the `include` directives for `%D%/calc/local.mk` and `%D%/simple/local.mk`. Inclusion is the only real control surface here.

## Control Flow
Control flow is declarative: distribute the README, import the advanced Java calculator rules, and import the simpler Java example rules so the parent examples build can see both.

## Dependencies
It depends on the included local.mk fragments and on the parent examples infrastructure to evaluate it. No direct Java tool invocation occurs in this file.

## Integration Points
This file integrates the Java example suite into `sources/bison/examples/local.mk`. It is the single attachment point for all Java examples in the broader build.

## Risks
The main risk is omission: forgetting to include a new Java example fragment leaves it unbuilt and untested. Path drift is the most likely failure mode in such a small coordinator file.

## Test/Build Signals
Signals are the inclusion of both Java sub-fragments and the distribution of `%D%/README.md`. Actual test/build registration happens only in the included files.
