# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/null-deref-1.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `ERROR: AddressSanitizer:?`. The harness mode is driven by `run`. It is meant to trigger a failing sanitizer/runtime outcome rather than a clean success path.

## Important APIs and data structures
Defined entry points/helpers include `__attribute__`, `main`. The exercised APIs are ordinary calls such as `NullDeref`, `main`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `ERROR: AddressSanitizer:? SEGV on unknown address\[^\n\r]*` according to the embedded directives.

## Dependencies
The file depends on harness-supplied compiler flags `"-fno-omit-frame-pointer -fno-shrink-wrap -fno-ipa-modref"`, `"-mno-omit-leaf-frame-pointer" { target { i?86-*-* x86_64-*-*`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. Runtime-output matching also ties the test to backtrace formatting and sanitizer wording.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Output regexes can also be platform-sensitive when symbolization, addresses, or line mappings differ.

## Test/build signals
- Harness action: run.
- Primary compiler options: "-fno-omit-frame-pointer -fno-shrink-wrap -fno-ipa-modref".
- Additional compiler options: "-mno-omit-leaf-frame-pointer" { target { i?86-*-* x86_64-*-*.
- Expected failing mode: "asan".
- Checked diagnostics/output fragments: `ERROR: AddressSanitizer:? SEGV on unknown address\[^\n\r]*`, `0x\[0-9a-f\]+ \[^\n\r]*pc 0x\[0-9a-f\]+.*(\n|\r\n|\r)`, ` #0 0x\[0-9a-f\]+ +(in \[^\n\r]*NullDeref\[^\n\r]* (\[^\n\r]*null-deref-1.c:10|\[^\n\r]*:0|\[^\n\r]*\\+0x\[0-9a-z\]*)|\[(\])\[^\n\r]*(\n|\r\n|\r)`, ` #1 0x\[0-9a-f\]+ +(in _*main (\[^\n\r]*null-deref-1.c:15|\[^\n\r]*:0|\[^\n\r]*\\+0x\[0-9a-z\]*)|\[(\])\[^\n\r]*(\n|\r\n|\r)`.
