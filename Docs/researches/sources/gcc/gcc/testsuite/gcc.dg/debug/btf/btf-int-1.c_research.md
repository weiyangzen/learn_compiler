# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-int-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for BTF debug-type emission, record shaping, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Check for 9 BTF_KIND_INT types.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "\[\t \]0x1000000\[\t \]+\[^\n\]*btt_info" 9, { scan-assembler-times "\[\t \]0x10000\[0-9a-zA-Z\]{2, { scan-assembler-times "\[\t \]0x\[0-9a-zA-Z\]{2, { scan-assembler-times "\[\t \]0x\[0-9a-zA-Z\]\[\t \]+\[^\n\]*bti_encoding" 1, { scan-assembler-times "\[\t \]0x40000\[0-9a-zA-Z\]{2, { scan-assembler-times "ascii \"unsigned char.0\"\[\t \]+\[^\n\]*btf_string" 1, and 7 more.

## Important APIs/Data Structures
- File-scope objects or sentinels: a, b, c, d, e, f, and 3 more.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 3 `for` occurrences. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "\[\t \]0x1000000\[\t \]+\[^\n\]*btt_info" 9, { scan-assembler-times "\[\t \]0x10000\[0-9a-zA-Z\]{2, { scan-assembler-times "\[\t \]0x\[0-9a-zA-Z\]{2, { scan-assembler-times "\[\t \]0x\[0-9a-zA-Z\]\[\t \]+\[^\n\]*bti_encoding" 1, { scan-assembler-times "\[\t \]0x40000\[0-9a-zA-Z\]{2, { scan-assembler-times "ascii \"unsigned char.0\"\[\t \]+\[^\n\]*btf_string" 1, and 7 more.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-int-1.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 48 source lines, 2029 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
