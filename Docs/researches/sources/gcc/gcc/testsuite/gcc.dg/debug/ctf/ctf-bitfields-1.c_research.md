# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-bitfields-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for CTF debug-type emission, qualifier/layout encoding, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `CTF generation for bitfields. In this testcase, two slices are expected - one for enum and the other for int. CTF slices are unnamed records.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gctf -dA, dg-final: { scan-assembler-times "\[\t \]0x2\[\t \]+\[^\n\]*cts_bits" 1, { scan-assembler-times "\[\t \]0x3\[\t \]+\[^\n\]*cts_bits" 1, { scan-assembler-times "\[\t \]0\[\t \]+\[^\n\]*ctt_name" 2.

## Important APIs/Data Structures
- `struct` types with observable layout/metadata roles: quickcolor.
- `enum` types called out by the testcase: color.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 3 `for` occurrences. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gctf -dA, dg-final: { scan-assembler-times "\[\t \]0x2\[\t \]+\[^\n\]*cts_bits" 1, { scan-assembler-times "\[\t \]0x3\[\t \]+\[^\n\]*cts_bits" 1, { scan-assembler-times "\[\t \]0\[\t \]+\[^\n\]*ctt_name" 2.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-bitfields-1.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 30 source lines, 641 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
