# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/string-ops-concat-pair.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `heap-based buffer overflow`.

## Important APIs and data structures
Defined entry points/helpers include `alloc_dup_of_concatenated_pair_1_correct`, `alloc_dup_of_concatenated_pair_1_incorrect`, `alloc_dup_of_concatenated_pair_2_correct`, `alloc_dup_of_concatenated_pair_2_incorrect`. The exercised APIs are ordinary calls such as `alloc_dup_of_concatenated_pair_1_correct`, `alloc_dup_of_concatenated_pair_1_incorrect`, `alloc_dup_of_concatenated_pair_2_correct`, `alloc_dup_of_concatenated_pair_2_incorrect`; GCC builtins such as `__builtin_strlen`, `__builtin_malloc`, `__builtin_memcpy`. Header dependencies visible in the source are `"../../gcc.dg/analyzer/analyzer-decls.h"`. Important data shapes include typedefs `size_t`.

## Control flow
Control is partitioned across helper routines `alloc_dup_of_concatenated_pair_1_correct`, `alloc_dup_of_concatenated_pair_1_incorrect`, `alloc_dup_of_concatenated_pair_2_correct`, `alloc_dup_of_concatenated_pair_2_incorrect`. Within that structure, the source uses conditional branches, explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `heap-based buffer overflow` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"../../gcc.dg/analyzer/analyzer-decls.h"`, the analyzer declaration shim `../../gcc.dg/analyzer/analyzer-decls.h`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `heap-based buffer overflow`, `PR analyzer/105899`, `heap-based buffer overflow`, `capacity: 'len_x \\+ len_y' bytes`, `capacity: '\\(len_x \\+ len_y\\)' bytes`.
