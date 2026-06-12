# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/attrib-1.c

## Purpose
This file is a AddressSanitizer regression test. The leading comment frames it as: PR sanitizer/55435 The harness mode is driven by `compile`.

## Important APIs and data structures
Defined entry points/helpers include `__attribute__`, `f2`, `f3`, `f5`, `f6`. The exercised APIs are ordinary calls such as `f1`, `f2`, `f3`, `__typeof`, `f4`, `f5`, `f6`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control is partitioned across helper routines `__attribute__`, `f2`, `f3`, `f5`, `f6`. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `attribute ignored` according to the embedded directives.

## Dependencies
The file depends on the default GCC testsuite compile environment. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. `dg-final` checks make the file sensitive to post-pass dumps, so the integration boundary includes GCC internal pass naming and emitted dump text.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Because many checks match diagnostic text, even wording-only changes can fail the test despite unchanged semantics. Tree-dump assertions are especially fragile because harmless pass refactoring can rename dumps or alter statement spelling.

## Test/build signals
- Harness action: compile.
- Checked diagnostics/output fragments: `attribute ignored`, `attribute ignored`.
