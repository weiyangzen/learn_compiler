# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/strtok-3.c

## Purpose
This file is a GCC static analyzer regression test. It concentrates on `calling 'strtok' for first time with NULL as argument 1 has undefined behavior \\\[CWE-476\\\] \\\[-Wanalyzer-undefined-behavior-strtok\\\]`.

## Important APIs and data structures
Defined entry points/helpers include `main`. The exercised APIs are ordinary calls such as `strtok`, `nonnull`, `main`; externally declared hooks including `strtok`. Header dependencies visible in the source are `"../../gcc.dg/analyzer/analyzer-decls.h"`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses conditional branches, explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `calling 'strtok' for first time with NULL as argument 1 has undefined behavior \\\[CWE-476\\\] \\\[-Wanalyzer-undefined-behavior-strtok\\\]` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `"../../gcc.dg/analyzer/analyzer-decls.h"`, the analyzer declaration shim `../../gcc.dg/analyzer/analyzer-decls.h`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is the analyzer diagnostics pipeline: the source encodes the paths that should produce warnings, `dg-bogus` suppressions, or explanatory `dg-message` breadcrumbs.

## Risks
The dominant risk is analyzer false-positive or false-negative churn when path exploration, state merging, or ownership modeling changes. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics.

## Test/build signals
- Checked diagnostics/output fragments: `calling 'strtok' for first time with NULL as argument 1 has undefined behavior \\\[CWE-476\\\] \\\[-Wanalyzer-undefined-behavior-strtok\\\]`, `calling 'char\\* strtok\\(char\\*, const char\\*\\)' for first time with NULL as argument 1 has undefined behavior \\\[CWE-476\\\] \\\[-Wanalyzer-undefined-behavior-strtok\\\]`, `some implementations of 'strtok' may crash on such input`, `some implementations of 'char\\* strtok\\(char\\*, const char\\*\\)' may crash on such input`.
