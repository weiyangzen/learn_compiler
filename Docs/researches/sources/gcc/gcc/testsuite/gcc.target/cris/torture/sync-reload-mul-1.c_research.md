# Research: sources/gcc/gcc/testsuite/gcc.target/cris/torture/sync-reload-mul-1.c

## Purpose
This target-specific compile test drives __atomic_fetch_add through the frontend and backend so emitted code, lowering choices, or operand constraints stay stable.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__atomic_fetch_add`.
- Defined functions/entry points: `_gfortran_caf_event_post`.

## Control Flow
The file builds around `_gfortran_caf_event_post`. Declarations and macros set up target-specific operands first, then each function drives the behavior under test directly, often with immediate constant checks or simple branching.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path. It also depends on frontend recognition and backend lowering for __atomic_fetch_add.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text.

## Test/Build Signals
The main signal is whether the translation unit compiles or assembles successfully under the declared target options.
