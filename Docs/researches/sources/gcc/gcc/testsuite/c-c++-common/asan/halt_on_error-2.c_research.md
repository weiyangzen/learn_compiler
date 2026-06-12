# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/halt_on_error-2.c

## Purpose
This file is a AddressSanitizer regression test. The leading comment frames it as: Test recovery mode. The harness mode is driven by `run`. It is meant to trigger a failing sanitizer/runtime outcome rather than a clean success path.

## Important APIs and data structures
Defined entry points/helpers include `main`. The exercised APIs are ordinary calls such as `main`, `volatile`; GCC builtins such as `__builtin_memset`. Header dependencies visible in the source are `<string.h>`. Important data shapes include arrays `x[1D]`.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `WRITE of size 11 at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r).*` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `<string.h>`, harness-supplied compiler flags `"-fsanitize-recover=address"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. Runtime-output matching also ties the test to backtrace formatting and sanitizer wording.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Output regexes can also be platform-sensitive when symbolization, addresses, or line mappings differ.

## Test/build signals
- Harness action: run.
- Primary compiler options: "-fsanitize-recover=address".
- Expected failing mode: "asan".
- Checked diagnostics/output fragments: `WRITE of size 11 at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r).*`.
- Output pruning: "\[^\n\r]*READ of size 1 at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r).*"; "\[^\n\r]*WRITE of size 1 at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r).*"; "\[^\n\r]*READ of size 1 at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r).*".
