# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/bitfield-2.c

## Purpose
This file is a AddressSanitizer regression test. The leading comment frames it as: Check that Asan correctly instruments bitfields with non-round offset. The harness mode is driven by `run`. It is meant to trigger a failing sanitizer/runtime outcome rather than a clean success path.

## Important APIs and data structures
Defined entry points/helpers include `__attribute__`, `main`. The exercised APIs are ordinary calls such as `f`, `main`. Important data shapes include structs `A`.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `ERROR: AddressSanitizer: stack-buffer-overflow` according to the embedded directives.

## Dependencies
The file depends on the default GCC testsuite compile environment. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. Runtime-output matching also ties the test to backtrace formatting and sanitizer wording.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Output regexes can also be platform-sensitive when symbolization, addresses, or line mappings differ.

## Test/build signals
- Harness action: run.
- Expected failing mode: "asan".
- Checked diagnostics/output fragments: `ERROR: AddressSanitizer: stack-buffer-overflow`.
