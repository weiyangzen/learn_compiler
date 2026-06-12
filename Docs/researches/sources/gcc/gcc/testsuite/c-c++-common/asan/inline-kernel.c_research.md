# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/inline-kernel.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `inline kernel`. The harness mode is driven by `compile`.

## Important APIs and data structures
Defined entry points/helpers include `__attribute__`, `sanitize_this`. The exercised APIs are ordinary calls such as `no_sanitize`, `do_not_sanitize`, `sanitize_this`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control is partitioned across helper routines `__attribute__`, `sanitize_this`. The interesting path is whatever code shape causes the expected dump pattern, successful compile, or runtime instrumentation behavior.

## Dependencies
The file depends on harness-supplied compiler flags `"-fno-sanitize=address -fsanitize=kernel-address -c -O3 -fdump-tree-optimized -ffat-lto-objects"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. `dg-final` checks make the file sensitive to post-pass dumps, so the integration boundary includes GCC internal pass naming and emitted dump text.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Tree-dump assertions are especially fragile because harmless pass refactoring can rename dumps or alter statement spelling.

## Test/build signals
- Harness action: compile.
- Primary compiler options: "-fno-sanitize=address -fsanitize=kernel-address -c -O3 -fdump-tree-optimized -ffat-lto-objects".
- Post-pass dump checks: `{ scan-tree-dump-times "Function do_not_sanitize" 1 "optimized"`.
