# Research: sources/gcc/gcc/testsuite/gcc.dg/cmp-mem-const-4.c

## Purpose
Checks RTL combine narrowing of memory-vs-constant comparisons, using paired relational forms to prove the combine pass recognizes equivalent byte-, halfword-, or word-sized tests.

## Important APIs/Data Structures
Defined functions: `ge_2bytes_a`. Each file pairs two comparison helpers whose operators differ but whose thresholds should collapse to the same narrow compare in RTL combine dumps.

## Control Flow
Each file exposes two one-line comparison functions. The control-flow interest is in compile-time equivalence: combine should rewrite both comparisons to the same narrow memory compare class, which the dump scan checks.

## Dependencies
Primary DejaGnu controls: `dg-do compile { target { lp64 && { ! { sparc*-*-* hppa*-*-*, dg-options "-O2 -fdump-rtl-combine-details", dg-final { scan-rtl-dump "narrow comparison from mode .I to HI" "combine"`.

## Integration Points
Integrates with RTL combine dumps. Source expressions are merely seeds for backend recognition, and the `scan-rtl-dump` directives are the consumer of that backend state.

## Risks
The risk is overly aggressive or missing narrowing in combine. Either side can matter: missed narrowing loses performance, while incorrect narrowing changes comparison semantics against high bits in memory.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-O2 -fdump-rtl-combine-details"`. Relies on post-build dump or assembler scans.
