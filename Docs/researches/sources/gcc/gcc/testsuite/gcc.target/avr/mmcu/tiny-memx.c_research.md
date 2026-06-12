# Research: sources/gcc/gcc/testsuite/gcc.target/avr/mmcu/tiny-memx.c

## Purpose
This file is a negative compile/assemble diagnostic test under GCC's AVR target testsuite. The pass/fail contract is a front-end diagnostic rather than a runtime result.

## Important APIs/Data Structures
Global/static state used by the test: `const __memx char ascmonth[] = "Jan"`.

## Control Flow
The file is declarative, so the interesting control flow is in the compiler pipeline rather than in source-level branching.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Harness options constrain the compile: `"-mmcu=avrtiny"`.

## Integration Points
This test integrates with the AVR multilib/device configuration layer through `-mmcu=...`, so backend feature selection is part of the contract.
The integration point is the front end and diagnostic pipeline rather than execution; this file exists to confirm the compiler rejects or warns on the expected construct.

## Risks
Primary risks: diagnostic wording or timing can shift across front-end refactors even when the underlying rule is unchanged; device-specific expectations may diverge when AVR feature tables or default library sequences change.

## Test/Build Signals
Harness configuration: mode=`compile`. options=`"-mmcu=avrtiny"`.
Expected errors: `"not supported"`.
