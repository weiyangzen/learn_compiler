# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/addr-space-2-1.c

## Purpose
This file is a runtime validation test under GCC's AVR target testsuite. It is wired around local helper content from "addr-space-2.h". Its main surface is macro-based, especially __as, __as. The pass/fail contract is a runtime result, typically through abort/exit behavior.

## Important APIs/Data Structures
Macros of note: `__as`, `__as`.

## Control Flow
The body is mostly an include wrapper, so the effective control flow is inherited from the included header and constrained by local compile options.

## Dependencies
Direct includes: `"addr-space-2.h"`.
Harness options constrain the compile: `"-std=gnu99 -Tavr51-flash1.x"`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.
Local headers tie this file to shared test fixtures, so behavior is partly centralized outside the translation unit while options remain local.

## Risks
Primary risks: torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`run { target { ! avr_tiny`. options=`"-std=gnu99 -Tavr51-flash1.x"`.
