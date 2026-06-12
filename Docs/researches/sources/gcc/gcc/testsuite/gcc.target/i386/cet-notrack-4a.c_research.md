# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-notrack-4a.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Function declarations only: `__attribute__`, `void`
- Relevant attributes: `nocf_check`

## Control Flow
Local control flow is minimal or absent. The test primarily relies on declarations, global data, macros, and compiler side effects rather than an explicit in-file execution path.

## Dependencies
- Compiler options: `-fcf-protection=none`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.

## Risks
- The test is narrowly targeted, so small backend or ABI adjustments can invalidate its assumptions even when broader functionality still works.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-fcf-protection=none`
