# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-prune-3.c

## Purpose
This file is a GCC `gcc.dg` testcase for BTF debug-type emission, record shaping, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Test that -gprune-btf does not prune through array members.`. The executable surface is concentrated in foo. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -gbtf -gprune-btf -dA, dg-final: { scan-assembler "TYPE \[0-9\]+ BTF_KIND_FWD 'file', { scan-assembler "TYPE \[0-9\]+ BTF_KIND_STRUCT 'A', { scan-assembler "TYPE \[0-9\]+ BTF_KIND_STRUCT 'B', { scan-assembler "TYPE \[0-9\]+ BTF_KIND_STRUCT 'C'.

## Important APIs/Data Structures
- Function definitions under test: foo.
- Declared helper or external entry points: long.
- `struct` types with observable layout/metadata roles: A, B, C.

## Control Flow
Control reaches the interesting behavior through foo. Visible control constructs include 1 `return`. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -gbtf -gprune-btf -dA, dg-final: { scan-assembler "TYPE \[0-9\]+ BTF_KIND_FWD 'file', { scan-assembler "TYPE \[0-9\]+ BTF_KIND_STRUCT 'A', { scan-assembler "TYPE \[0-9\]+ BTF_KIND_STRUCT 'B', { scan-assembler "TYPE \[0-9\]+ BTF_KIND_STRUCT 'C'.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-prune-3.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 35 source lines, 842 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
