# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-prune-maps.c

## Purpose
This file is a GCC `gcc.dg` testcase for BTF debug-type emission, record shaping, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Test special meaning of .maps section for BTF when pruning. For global variables of struct type placed in this section, we must treat members as though they are used directly, always collecting pointee types. Therefore, full type information for struct keep_me should be emitted.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -gbtf -gprune-btf -dA, dg-final: { scan-assembler-not "BTF_KIND_FWD 'keep_me', { scan-assembler "BTF_KIND_STRUCT 'keep_me'.

## Important APIs/Data Structures
- `struct` types with observable layout/metadata roles: keep_me.
- GCC-specific attributes exercised directly: section (".maps".

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 2 `for` occurrences. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -gbtf -gprune-btf -dA, dg-final: { scan-assembler-not "BTF_KIND_FWD 'keep_me', { scan-assembler "BTF_KIND_STRUCT 'keep_me'.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-prune-maps.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Attribute-sensitive cases can change behavior when front-end metadata propagation or target hooks are adjusted. Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 20 source lines, 633 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
