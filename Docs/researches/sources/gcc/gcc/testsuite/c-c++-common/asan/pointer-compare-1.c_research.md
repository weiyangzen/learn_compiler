# Research: sources/gcc/gcc/testsuite/c-c++-common/asan/pointer-compare-1.c

## Purpose
This file is a AddressSanitizer regression test. It concentrates on `ERROR: AddressSanitizer: invalid-pointer-pair.*`. The harness mode is driven by `run`.

## Important APIs and data structures
Defined entry points/helpers include `__attribute__`, `main`. The exercised APIs are ordinary calls such as `foo`, `main`, `__asm`; GCC builtins such as `__builtin_malloc`, `__builtin_free`. State is mostly carried through scalars, pointers, and temporary expressions rather than custom aggregates.

## Control flow
Control enters through `main` and drives the test scenario directly. Within that structure, the source uses explicit returns to explore analyzer or sanitizer state transitions. The interesting path is the one that should surface or suppress `ERROR: AddressSanitizer: invalid-pointer-pair.*` according to the embedded directives.

## Dependencies
The file depends on harness-supplied compiler flags `"-fsanitize=address,pointer-compare"`, `"-fno-section-anchors"`, `"-msdata=none" { target { powerpc*-*-*`, `"-msmall-data-limit=0" { target { riscv*-*-*`. Forward declarations and builtin names are intentionally written inline so that the test stays self-contained and does not need broader project headers.

## Integration points
The source integrates with the DejaGnu-based GCC testsuite through embedded `dg-*` directives. Its primary integration point is AddressSanitizer lowering and runtime reporting, either through tree-dump scans or through expected crash/output patterns. Runtime-output matching also ties the test to backtrace formatting and sanitizer wording.

## Risks
The dominant risk is brittleness around instrumentation details, shadow-memory policy, or runtime report formatting. Output regexes can also be platform-sensitive when symbolization, addresses, or line mappings differ.

## Test/build signals
- Harness action: run.
- Primary compiler options: "-fsanitize=address,pointer-compare".
- Additional compiler options: "-fno-section-anchors"; "-msdata=none" { target { powerpc*-*-*; "-msmall-data-limit=0" { target { riscv*-*-*.
- Checked diagnostics/output fragments: `ERROR: AddressSanitizer: invalid-pointer-pair.*`, `ERROR: AddressSanitizer: invalid-pointer-pair.*`, `ERROR: AddressSanitizer: invalid-pointer-pair.*`, `ERROR: AddressSanitizer: invalid-pointer-pair.*`, `ERROR: AddressSanitizer: invalid-pointer-pair.*`, `ERROR: AddressSanitizer: invalid-pointer-pair.*`....
