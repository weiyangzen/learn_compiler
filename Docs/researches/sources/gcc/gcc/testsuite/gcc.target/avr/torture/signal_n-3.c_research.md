# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/signal_n-3.c

## Purpose
This file is a negative compile/assemble diagnostic test under GCC's AVR target testsuite. The pass/fail contract is a front-end diagnostic rather than a runtime result.

## Important APIs/Data Structures
The file is intentionally small; its effective API is the test body plus the `dg-*` directives that define success conditions.

## Control Flow
The file is declarative, so the interesting control flow is in the compiler pipeline rather than in source-level branching.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Harness options constrain the compile: `"-Wattributes"`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.
The integration point is the front end and diagnostic pipeline rather than execution; this file exists to confirm the compiler rejects or warns on the expected construct.

## Risks
Primary risks: diagnostic wording or timing can shift across front-end refactors even when the underlying rule is unchanged; torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`compile`. options=`"-Wattributes"`.
Expected errors: `"expects a constant positive integer"`; `"expects a constant positive integer"`; `"expects a constant positive integer"`; `"expects a constant positive integer"`.
Expected warnings: `"attribute ignored on non-ISR"`.
