# Research: sources/gcc/gcc/testsuite/gcc.target/arc/movv2hi-be.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/movv2hi-be.c` is a runtime-focused ARC testsuite case that executes small helpers for movv2hi be and depends on target options such as "-O2".

## Important APIs/Data Structures
- Defined functions: `__attribute__, main`.
- Named data structures or aliases: `v`.
- Builtins or intrinsics under test: `__builtin_abort`.
- GCC attributes that materially affect behavior: `vector_size(4, noinline`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `main` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Direct compile options: `"-O2"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Runtime and ABI-layout checks can fail for legitimate backend changes if register allocation, padding, or calling convention details move. Attribute-driven tests depend on frontend parsing and backend honoring the exact attribute semantics.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2"`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
