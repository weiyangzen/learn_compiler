# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-struct-2.c

## Purpose
This file is a GCC `gcc.dg` testcase for BTF debug-type emission, record shaping, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Expect a struct with 3 members - 'f' is present but is of data type void.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "\[\t \]0x4000003\[\t \]+\[^\n\]*btt_info" 1, { scan-assembler-times " MEMBER 'f' idx=1\[\\r\\n\]+\[^\\r\\n\]*0\[\t \]+\[^\n\]*btm_type: void" 1.

## Important APIs/Data Structures
- `struct` types with observable layout/metadata roles: with_float.
- GCC-specific attributes exercised directly: __vector_size__(16.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 2 `for` occurrences. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "\[\t \]0x4000003\[\t \]+\[^\n\]*btt_info" 1, { scan-assembler-times " MEMBER 'f' idx=1\[\\r\\n\]+\[^\\r\\n\]*0\[\t \]+\[^\n\]*btm_type: void" 1.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-struct-2.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Attribute-sensitive cases can change behavior when front-end metadata propagation or target hooks are adjusted. Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 20 source lines, 740 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
