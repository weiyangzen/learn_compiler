# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/memcmp-1.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `ERROR: AddressSanitizer: stack-buffer-overflow.*(\n|\r\n|\r)`. The harness mode is driven by `run`. It is meant to trigger a failing sanitizer/runtime outcome rather than a clean success path.

## Important APIs and data structures
Defined entry points/helpers include `main`. The exercised APIs are ordinary calls such as `main`, `memcmp`, `in`. Header dependencies visible in the source are `<string.h>`. Important data shapes include arrays `a1[1D]`, `a2[1D]`.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `ERROR: AddressSanitizer: stack-buffer-overflow.*(\n|\r\n|\r)` according to the embedded directives.

## Dependencies
The file depends on compile-time headers `<string.h>`, harness-supplied compiler flags `"-fno-builtin-memcmp"`, `"-D_FORTIFY_SOURCE=0 -gdwarf-3" { target *-*-darwin*`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. Runtime-output matching also ties the test to backtrace formatting and sanitizer wording.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Output regexes can also be platform-sensitive when symbolization, addresses, or line mappings differ.

## Test/build signals
- Harness action: run.
- Primary compiler options: "-fno-builtin-memcmp".
- Additional compiler options: "-D_FORTIFY_SOURCE=0 -gdwarf-3" { target *-*-darwin*.
- Expected failing mode: "asan".
- Checked diagnostics/output fragments: `ERROR: AddressSanitizer: stack-buffer-overflow.*(\n|\r\n|\r)`, ` #\[1-9\] 0x\[0-9a-f\]+ +(in _*(interceptor_|wrap_|)memcmp|\[(\])\[^\n\r]*(\n|\r\n|\r)`, ` #\[2-9\] 0x\[0-9a-f\]+ +(in _*main|\[(\])\[^\n\r]*(\n|\r\n|\r)`, ` #\[0-9\] 0x\[0-9a-f\]+ +(in MemcmpInterceptorCommon|\[(\])\[^\n\r]*(\n|\r\n|\r)`, ` #\[1-9\] 0x\[0-9a-f\]+ +(in (memcmp|bcmp)|\[(\])\[^\n\r]*(\n|\r\n|\r)`.
