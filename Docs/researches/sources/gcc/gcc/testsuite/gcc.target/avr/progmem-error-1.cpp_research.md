# Research: sources/gcc/gcc/testsuite/gcc.target/avr/progmem-error-1.cpp

## Purpose
This file is a negative compile/assemble diagnostic test under GCC's AVR target testsuite. It is wired around local helper content from "progmem.h". The pass/fail contract is a front-end diagnostic rather than a runtime result. The filename indicates it preserves behavior for the regression tracked by `progmem-error-1.cpp`.

## Important APIs/Data Structures
Global/static state used by the test: `char str[] PROGMEM = "Hallo"`.

## Control Flow
The body is mostly an include wrapper, so the effective control flow is inherited from the included header and constrained by local compile options.

## Dependencies
Direct includes: `"progmem.h"`.

## Integration Points
The integration point is the front end and diagnostic pipeline rather than execution; this file exists to confirm the compiler rejects or warns on the expected construct.
Local headers tie this file to shared test fixtures, so behavior is partly centralized outside the translation unit while options remain local.

## Risks
Primary risks: diagnostic wording or timing can shift across front-end refactors even when the underlying rule is unchanged.

## Test/Build Signals
Harness configuration: mode=`compile`.
Expected errors: `"must be const" "" { target avr-*-*`.
