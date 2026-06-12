# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/builtins-error.c

## Purpose
This file is a negative compile/assemble diagnostic test under GCC's AVR target testsuite. The executable logic centers on insert, delay. The pass/fail contract is a front-end diagnostic rather than a runtime result.

## Important APIs/Data Structures
`insert(long a)`: returns/operates as `char` and is part of the test surface.
`delay(long a)`: returns/operates as `void` and is part of the test surface.

## Control Flow
There is no standalone `main`; the file defines helper routines or a single code-shape probe that the harness compiles or links.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Compiler builtins used: `__builtin_avr_delay_cycles`, `__builtin_avr_insert_bits`.
Harness options constrain the compile: `"-ffat-lto-objects"`.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.
The integration point is the front end and diagnostic pipeline rather than execution; this file exists to confirm the compiler rejects or warns on the expected construct.

## Risks
Primary risks: diagnostic wording or timing can shift across front-end refactors even when the underlying rule is unchanged; torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
Harness configuration: mode=`assemble`. options=`"-ffat-lto-objects"`.
Expected errors: `"expects a compile time"`; `"expects a compile time"`.
