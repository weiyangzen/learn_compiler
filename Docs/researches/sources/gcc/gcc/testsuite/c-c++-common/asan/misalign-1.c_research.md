# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/misalign-1.c

## Purpose
This file is a AddressSanitizer regression test. The leading comment frames it as: "*" "-O2 -Wno-address-of-packed-member" The harness mode is driven by `run { target { ilp32 || lp64`. It is meant to trigger a failing sanitizer/runtime outcome rather than a clean success path.

## Important APIs and data structures
Defined entry points/helpers include `__attribute__`, `main`. The exercised APIs are ordinary calls such as `foo`, `bar`, `baz`, `main`, `volatile`; GCC builtins such as `__builtin_abort`. Important data shapes include structs `S`, `T`, arrays `a[1D]`, `b[1D]`.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses conditional branches, explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `ERROR: AddressSanitizer:\[^\n\r]*on address\[^\n\r]*` according to the embedded directives.

## Dependencies
The file depends on harness-supplied compiler flags `"-fno-omit-frame-pointer" { target *-*-darwin*`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. Runtime-output matching also ties the test to backtrace formatting and sanitizer wording.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Output regexes can also be platform-sensitive when symbolization, addresses, or line mappings differ.

## Test/build signals
- Harness action: run { target { ilp32 || lp64.
- Additional compiler options: "-fno-omit-frame-pointer" { target *-*-darwin*.
- Skip conditions: "" { *-*-*.
- Expected failing mode: "asan".
- Checked diagnostics/output fragments: `ERROR: AddressSanitizer:\[^\n\r]*on address\[^\n\r]*`, `0x\[0-9a-f\]+ at pc 0x\[0-9a-f\]+ bp 0x\[0-9a-f\]+ sp 0x\[0-9a-f\]+\[^\n\r]*(\n|\r\n|\r)`, `\[^\n\r]*READ of size 4 at 0x\[0-9a-f\]+ thread T0\[^\n\r]*(\n|\r\n|\r)`, ` #0 0x\[0-9a-f\]+ +(in _*foo(\[^\n\r]*misalign-1.c:1\[01]|\[^\n\r]*:0|\[^\n\r]*\\+0x\[0-9a-z\]*)|\[(\])\[^\n\r]*(\n|\r\n|\r)`, ` #1 0x\[0-9a-f\]+ +(in _*main (\[^\n\r]*misalign-1.c:3\[45]|\[^\n\r]*:0|\[^\n\r]*\\+0x\[0-9a-z\]*)|\[(\]).*(\n|\r\n|\r)`.
