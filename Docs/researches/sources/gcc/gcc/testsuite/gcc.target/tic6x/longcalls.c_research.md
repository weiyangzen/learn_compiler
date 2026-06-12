# Research: sources/gcc/gcc/testsuite/gcc.target/tic6x/longcalls.c

## Purpose
This TIC6x test covers ABI, instruction selection, library-call avoidance, weak/long-call lowering, or floating-point codegen details specific to the TI C6x backend.

## Important APIs/Data Structures
Functions under test: `__attribute__`, `bar`. Target intrinsics/macros: `_attribute__()`. State carriers/global data: `x = 5;`, `x = 5;`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Key compiler options: `-O2 -mlong-calls`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
Call-lowering tests are sensitive to linker model assumptions and may fail if backend call relaxation or section placement rules change.

## Test/Build Signals
`\\tcall\[p\]*\[\\t ]*.s` must appear 3 time(s). Assembly must contain `call\[p\]*\[\\t ]*.s.\[\\t ]*.f`. Assembly must not contain `call\[p\]*\[\\t ]*.s.\[\\t ]*.g`. Assembly must not contain `call\[p\]*\[\\t ]*.s.\[\\t ]*.h`. Primary build flags: `-O2 -mlong-calls`.
