# Research: sources/gcc/gcc/testsuite/gcc.dg/cleanup-6.c

## Purpose
Checks that an inline cleanup helper is optimized away as expected and does not remain as a visible call in assembly.

## Important APIs/Data Structures
Defined functions: `xyzzy`. The essential API is GCC's `__attribute__((cleanup(handler)))`, sometimes combined with `_Unwind_ForcedUnwind`, `signal`/`sigaction`, `sigaltstack`, or `__builtin_alloca` to stress unwinding paths.

## Control Flow
The source declares a local with an inline cleanup helper and depends on optimization to inline away any standalone helper symbol before assembly output is checked.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-O", dg-final { scan-assembler-not "xyzzy"`. Exception-focused variants depend on libunwind entry points, signal support, and `exceptions` effective-target coverage; several also skip HP-UX where required unwind flags are missing.

## Integration Points
Crosses the front end, gimplifier, EH lowering, and sometimes OS signal or unwinder ABIs. The cleanup handler itself is the observable integration point because it must execute at exactly the right unwinding boundary.

## Risks
These files target edge cases where cleanup semantics cross optimizers, EH edges, and OS signal unwinding. Risks include missed handler execution, wrong handler argument type, duplicate cleanup runs, or broken unwind metadata.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-O"`. Relies on post-build dump or assembler scans.
