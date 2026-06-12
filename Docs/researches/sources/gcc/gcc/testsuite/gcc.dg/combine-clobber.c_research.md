# Research: sources/gcc/gcc/testsuite/gcc.dg/combine-clobber.c

## Purpose
Checks that the RTL combine pass still attempts a three-insn combine across a clobber when the final pattern logically supports it.

## Important APIs/Data Structures
Defined functions: `f`. These tests care more about generated RTL than source-level APIs; the functions are tiny carriers for patterns like equality-negation, masked low-part compare, and `(~a) >> shift` idioms.

## Control Flow
The functions are single-expression carriers. Their source shape is chosen to synthesize a known RTL sequence, and the real control flow is the backend pipeline ending in a dump scan.

## Dependencies
Primary DejaGnu controls: `dg-do compile { target i?86-*-* x86_64-*-*, dg-options "-O2 -fdump-rtl-combine-all", dg-final { scan-rtl-dump {neg:SI[^:]*eq:SI[^:]*:SI`. Backend-oriented files depend on architecture filters or data-model predicates so the expected RTL shape is stable enough for dump scanning.

## Integration Points
Integrates with RTL combine and target-specific lowering. The user-visible artifact is not a return value but a recognizable RTL fragment or the absence of a miscompile on a carefully chosen runtime input.

## Risks
These are backend regression sentinels. Small RTL canonicalization changes can expose latent combine bugs or force benign textual differences that require synchronized test updates.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-O2 -fdump-rtl-combine-all"`. Relies on post-build dump or assembler scans.
