# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/heap-overflow-1.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `READ of size 1 at 0x\[0-9a-f\]+ thread T0.*(\n|\r\n|\r)`. The harness mode is driven by `run`. It is meant to trigger a failing sanitizer/runtime outcome rather than a clean success path.

## Important APIs and data structures
Defined entry points/helpers include `main`. The exercised APIs are ordinary calls such as `memset`, `malloc`, `free`, `main`; externally declared hooks including `memset`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `READ of size 1 at 0x\[0-9a-f\]+ thread T0.*(\n|\r\n|\r)` according to the embedded directives.

## Dependencies
The file depends on harness-supplied compiler flags `"-fno-builtin-malloc -fno-builtin-free -fno-builtin-memset"`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. Runtime-output matching also ties the test to backtrace formatting and sanitizer wording.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Output regexes can also be platform-sensitive when symbolization, addresses, or line mappings differ.

## Test/build signals
- Harness action: run.
- Primary compiler options: "-fno-builtin-malloc -fno-builtin-free -fno-builtin-memset".
- Expected failing mode: "asan".
- Checked diagnostics/output fragments: `READ of size 1 at 0x\[0-9a-f\]+ thread T0.*(\n|\r\n|\r)`, ` #0 0x\[0-9a-f\]+ +(in _*main (\[^\n\r]*heap-overflow-1.c:21|\[^\n\r]*:0|\[^\n\r]*\\+0x\[0-9a-z\]*)|\[(\]).*(\n|\r\n|\r)`, `\[^\n\r]*0x\[0-9a-f\]+ is located 0 bytes after 10-byte region\[^\n\r]*(\n|\r\n|\r)`, `\[^\n\r]*allocated by thread T0 here:\[^\n\r]*(\n|\r\n|\r)`, ` #0 0x\[0-9a-f\]+ +(in _*(interceptor_|wrap_|)malloc|\[(\])\[^\n\r]*(\n|\r\n|\r)`, ` #1 0x\[0-9a-f\]+ +(in _*main (\[^\n\r]*heap-overflow-1.c:19|\[^\n\r]*:0|\[^\n\r]*\\+0x\[0-9a-z\]*)|\[(\])\[^\n\r]*(\n|\r\n|\r)`.
