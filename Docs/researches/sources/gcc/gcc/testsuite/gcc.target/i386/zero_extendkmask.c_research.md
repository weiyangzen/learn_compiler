# Research: sources/gcc/gcc/testsuite/gcc.target/i386/zero_extendkmask.c

## Purpose
- Checks AVX-512 mask-register value extension semantics and the backend path that materializes the zero-extended result.

## Important APIs/Data Structures
- Defines the executable test surface in `foo, foo1, foo2, foo3, foo4, foo5` and related helper routines.
- Important compiler-exposed entry points are `_mm512_mask_mov_ps, _mm512_cmpeq_pd_mask, _mm512_mask_mov_epi16, _mm512_mask_mov_epi8, _mm512_cmpeq_ps_mask, _mm512_cmp_epi16_mask`; these are the operations the test is really gating.

## Control Flow
- The driver requests `compile` mode, so success is defined by compilation and the post-compile scans rather than executing generated code.
- Feature selection is controlled by compiler options `-march=x86-64-v4 -O2`, which narrows the backend path under test.
- Final validation relies on DejaGnu post-processing, especially `scan-assembler-not {(?n)shr[bwl]; scan-assembler-not {(?n)movz[bw]`, to lock the backend onto a specific instruction, note, dump flag, or diagnostic pattern.

## Dependencies
- The real harness dependency is DejaGnu: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives supply the execution mode and oracle.

## Integration Points
- Within GCC this file integrates into the target-specific testsuite shard for its architecture; it contributes one narrow oracle that the DejaGnu harness runs alongside adjacent regressions.
- The main consumer is the compiler output stream itself: assembler or dump scanners in the harness interpret the emitted text as the pass/fail contract.

## Risks
- Assembler-string matching is brittle across backend refactors, mnemonic aliases, or scheduling changes that preserve semantics but alter textual output.
- The oracle is tightly coupled to the exact option set, so unrelated default-flag changes can flip the observed path and create surprising failures.

## Test/Build Signals
- Build mode: `compile`.
- Key flags: `-march=x86-64-v4 -O2`.
- Primary pass/fail signal: `scan-assembler-not {(?n)shr[bwl]` plus additional scan directives.
