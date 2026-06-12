# Research: sources/gcc/gcc/testsuite/gcc.target/tic6x/cold-lc.c

## Purpose
This TIC6x test covers ABI, instruction selection, library-call avoidance, weak/long-call lowering, or floating-point codegen details specific to the TI C6x backend.

## Important APIs/Data Structures
Functions under test: `dump_stack`, `die`. Target intrinsics/macros: `_attribute__()`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Key compiler options: `-O2 -mlong-calls`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
Call-lowering tests are sensitive to linker model assumptions and may fail if backend call relaxation or section placement rules change.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: `-O2 -mlong-calls`.
