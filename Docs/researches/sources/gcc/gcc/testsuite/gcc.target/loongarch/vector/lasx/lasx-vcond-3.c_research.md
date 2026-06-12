# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-vcond-3.c

## Purpose
This file tests conditional vectorization when one comparison operand is a constant immediate. The goal is to ensure GCC uses LASX immediate compare instructions where available.

## Important APIs/Data Structures
- `<stdint-gcc.h>` fixed-width types.
- `DEF_VCOND_VAR` macro generates loops comparing `aval` against a compile-time `IMM`.
- Signed cases use immediate `0`; unsigned cases use immediate `2`.
- Expanded predicates are `<`, `<=`, `==`, and `!=`.

## Control Flow
Each generated function loops over `n` elements, compares array data to a fixed constant, and chooses `x[i]` or `y[i]`. The compiler should recognize constant-operand opportunities and select immediate forms like `xvslti`, `xvslei`, and `xvseqi`.

## Dependencies
- `-O2 -ftree-vectorize -fno-unroll-loops -fno-vect-cost-model -mlasx`.
- GCC vectorizer and immediate-compare canonicalization.
- LASX immediate compare patterns, plus narrower VSX-like forms scanned in the same file.

## Integration Points
- Bridges scalar constant propagation with backend immediate compare instruction selection.
- Covers both signed and unsigned domains, plus float/double payload arrays controlled by integer comparisons.

## Risks
- The file is count-sensitive and includes both `xv*` and `v*` compare forms, so backend instruction-choice shifts can affect many expectations.
- It still does not validate runtime selection semantics.

## Test/Build Signals
- `dg-final` checks exact counts for `xvslti.*`, `xvslei.*`, `xvslei.*u`, and `xvseqi.*`, plus related `vslti`, `vslei`, and `vseqi` forms.
- Compile-only with strong dependence on vectorization and immediate legalization.
