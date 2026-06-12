# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-bitfields-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for BTF debug-type emission, record shaping, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Basic tests for BTF bitfields. The structure containing bitfield members should be marked with KIND_FLAG=1 The bitfield member offsets should be encoded as: (bit_size << 24) | bit_offset - (0xa << 24) | 0x20 - (0x7 << 24) | 0x2a - (0x13 << 24) | 0x40 - note that this is aligned to 0x40. - (0x13 << 24) | 0x31 - in case structures are packed.`. The executable surface is concentrated in main. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gbtf -dA, dg-require-effective-target: int32plus, dg-final: { scan-assembler-times "\[\t \]0x84000004\[\t \]+\[^\n\]*btt_info" 1, { scan-assembler-times "\[\t \]0xa000020\[\t \]+\[^\n\]*btm_offset" 1, { scan-assembler-times "\[\t \]0x700002a\[\t \]+\[^\n\]*btm_offset" 1, { scan-assembler-times "\[\t \]0x13000040\[\t \]+\[^\n\]*btm_offset" 1 { target { ! default_packed, { scan-assembler-times "\[\t \]0x13000031\[\t \]+\[^\n\]*btm_offset" 1 { target { default_packed.

## Important APIs/Data Structures
- Function definitions under test: main.
- `struct` types with observable layout/metadata roles: bitt, no_bitt.

## Control Flow
Control reaches the interesting behavior through main. Visible control constructs include 1 `for`, 1 `case`, 1 `return`. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gbtf -dA, dg-require-effective-target: int32plus, dg-final: { scan-assembler-times "\[\t \]0x84000004\[\t \]+\[^\n\]*btt_info" 1, { scan-assembler-times "\[\t \]0xa000020\[\t \]+\[^\n\]*btm_offset" 1, { scan-assembler-times "\[\t \]0x700002a\[\t \]+\[^\n\]*btm_offset" 1, { scan-assembler-times "\[\t \]0x13000040\[\t \]+\[^\n\]*btm_offset" 1 { target { ! default_packed, { scan-assembler-times "\[\t \]0x13000031\[\t \]+\[^\n\]*btm_offset" 1 { target { default_packed.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. A local `main` function makes the testcase self-driving, so no external driver is needed beyond the harness. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Target gating is explicit, which prevents false failures on configurations lacking the required backend hook, debug format, or platform ABI. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-bitfields-1.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 37 source lines, 1244 bytes, 4 directive categories, harness mode `compile`. The file carries its own driver entry point, so successful execution or link completion is a direct signal. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
