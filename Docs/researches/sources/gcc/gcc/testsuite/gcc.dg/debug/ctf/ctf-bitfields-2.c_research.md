# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-bitfields-2.c

## Purpose
This file is a GCC `gcc.dg` testcase for CTF debug-type emission, qualifier/layout encoding, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `The bitfield type (int) may be shared, but slices are not de-duplicated. In this testcase, it is expected to see a total of 6 CTF slices and 2 CTF integer types for the bitfields - unsigned long long and signed long long. cts_offset is the offset of the bitfield into a machine word. TBD - hardcoding cts_offset checks into the testcase will cause it to break across targets with different BIT_PER_WORD. Is there a way to add cts_offset related checks in the testcase?`. The executable surface is concentrated in main. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gctf -dA, dg-final: { scan-assembler-times "\[\t \]0x6\[\t \]+\[^\n\]*cts_type" 3, { scan-assembler-times "\[\t \]0x2\[\t \]+\[^\n\]*cts_type" 3, { scan-assembler-times "\[\t \]0xf\[\t \]+\[^\n\]*cts_bits" 2, { scan-assembler-times "\[\t \]0x21\[\t \]+\[^\n\]*cts_bits" 2, { scan-assembler-times "\[\t \]0x10\[\t \]+\[^\n\]*cts_bits" 2, { scan-assembler-times "ascii \"long long unsigned int.0\"\[\t \]+\[^\n\]*ctf_string" 1, and 1 more.

## Important APIs/Data Structures
- Function definitions under test: main.
- `struct` types with observable layout/metadata roles: fields.
- File-scope objects or sentinels: i.

## Control Flow
Control reaches the interesting behavior through main. Visible control constructs include 1 `for`, 1 `return`. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gctf -dA, dg-final: { scan-assembler-times "\[\t \]0x6\[\t \]+\[^\n\]*cts_type" 3, { scan-assembler-times "\[\t \]0x2\[\t \]+\[^\n\]*cts_type" 3, { scan-assembler-times "\[\t \]0xf\[\t \]+\[^\n\]*cts_bits" 2, { scan-assembler-times "\[\t \]0x21\[\t \]+\[^\n\]*cts_bits" 2, { scan-assembler-times "\[\t \]0x10\[\t \]+\[^\n\]*cts_bits" 2, { scan-assembler-times "ascii \"long long unsigned int.0\"\[\t \]+\[^\n\]*ctf_string" 1, and 1 more.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. A local `main` function makes the testcase self-driving, so no external driver is needed beyond the harness. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-bitfields-2.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 39 source lines, 1452 bytes, 3 directive categories, harness mode `compile`. The file carries its own driver entry point, so successful execution or link completion is a direct signal. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
