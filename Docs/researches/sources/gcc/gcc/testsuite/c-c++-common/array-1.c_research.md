# Research: sources/gcc/gcc/testsuite/c-c++-common/array-1.c

## Purpose
This file is a shared C/C++ frontend or optimizer regression test. The leading comment frames it as: PR c++/90947 - Simple lookup table of array of strings is miscompiled The harness mode is driven by `compile`.

## Important APIs and data structures
Defined entry points/helpers include `assert`, `f_a1_1`, `f_a2_1`, `f_a2_2`, `f_a2_2_2`, `f_sa2_2_2`. The exercised APIs are ordinary calls such as `assert`, `pr90947`, `f_a1_1`, `f_a2_1`, `f_a2_2`, `f_a2_2_2`, `f_sa2_2_2`; GCC builtins such as `__builtin_abort`. Important data shapes include structs `S`, arrays `a[1D]`, `a[3D]`.

## Control flow
Control is partitioned across helper routines `assert`, `f_a1_1`, `f_a2_1`, `f_a2_2`, `f_a2_2_2`, `f_sa2_2_2`. The interesting path is whatever code shape causes the expected dump pattern, successful compile, or runtime instrumentation behavior.

## Dependencies
The file depends on harness-supplied compiler flags `"-O1 -fdump-tree-optimized"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the common C/C++ frontend and optimization pipeline, usually by forcing a compile-time diagnostic or preserving a specific optimized form. `dg-final` checks make the file sensitive to post-pass dumps, so the integration boundary includes GCC internal pass naming and emitted dump text.

## Risks
The dominant risk is optimizer or frontend drift changing whether the intended shape is diagnosed or preserved. Tree-dump assertions are especially fragile because harmless pass refactoring can rename dumps or alter statement spelling.

## Test/build signals
- Harness action: compile.
- Primary compiler options: "-O1 -fdump-tree-optimized".
- Post-pass dump checks: `{ scan-tree-dump-not "abort" "optimized"`.
