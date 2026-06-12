# Research: sources/gcc/gcc/testsuite/gcc.dg/combine_ashiftrt_2.c

## Purpose
Checks a specific combine simplification from `not` plus arithmetic right shift into a signed compare-and-negate shape, validated through RTL dumps.

## Important APIs/Data Structures
Defined functions: `foo`. These tests care more about generated RTL than source-level APIs; the functions are tiny carriers for patterns like equality-negation, masked low-part compare, and `(~a) >> shift` idioms.

## Control Flow
The functions are single-expression carriers. Their source shape is chosen to synthesize a known RTL sequence, and the real control flow is the backend pipeline ending in a dump scan.

## Dependencies
Primary DejaGnu controls: `dg-do compile { target aarch64*-*-* arm*-*-* i?86-*-* microblaze-*-* mips*-*-* powerpc*-*-* sparc*-*-* x86_64-*-*, dg-require-effective-target ilp32, dg-options "-O2 -fdump-rtl-combine-all", dg-final { scan-rtl-dump "\\(neg:SI \\(ge:SI" "combine"`. Backend-oriented files depend on architecture filters or data-model predicates so the expected RTL shape is stable enough for dump scanning.

## Integration Points
Integrates with RTL combine and target-specific lowering. The user-visible artifact is not a return value but a recognizable RTL fragment or the absence of a miscompile on a carefully chosen runtime input.

## Risks
These are backend regression sentinels. Small RTL canonicalization changes can expose latent combine bugs or force benign textual differences that require synchronized test updates.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-O2 -fdump-rtl-combine-all"`. Relies on post-build dump or assembler scans.
