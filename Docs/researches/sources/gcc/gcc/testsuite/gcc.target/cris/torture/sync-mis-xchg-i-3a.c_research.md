# Research: sources/gcc/gcc/testsuite/gcc.target/cris/torture/sync-mis-xchg-i-3a.c

## Purpose
This target-specific runtime regression test executes a small program, compares target-sensitive results against constants, and aborts if code generation or builtin semantics regress.

## Important APIs/Data Structures
- Included dependencies: `"sync-mis-op-s-1.c"`.
- Harness mode: `run` with options `"-Dxchg -Dtype=int -Dmisalignment=3 -DTRAP_USING_ABORT -mno-trap-using-break8", "-mtrap-unaligned-atomic" { target cris-*-elf }`.

## Control Flow
Control flow is intentionally minimal. The file exists primarily as compiler input, with the real pass/fail signal coming from whether the backend accepts it and whether the surrounding DejaGnu directives match the generated result.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path. Local/source dependencies visible in the file are "sync-mis-op-s-1.c".

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text.

## Test/Build Signals
DejaGnu requests `run`. Key options are `"-Dxchg -Dtype=int -Dmisalignment=3 -DTRAP_USING_ABORT -mno-trap-using-break8", "-mtrap-unaligned-atomic" { target cris-*-elf }`.
