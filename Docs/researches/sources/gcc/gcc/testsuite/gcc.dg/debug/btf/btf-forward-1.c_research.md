# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-forward-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for BTF debug-type emission, record shaping, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Test BTF generation of forwards. Check that the KIND_FLAG (bit 31) of btt_info is set (1) for the forward to union, and not set (0) for forward to struct.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "\[\t \]0x87000000\[\t \]+\[^\n\]*btt_info" 1, { scan-assembler-times "\[\t \]0x7000000\[\t \]+\[^\n\]*btt_info" 1.

## Important APIs/Data Structures
- Typedef names that carry layout or debug-info expectations: fwd_st_t, fwd_un_t.
- `struct` types with observable layout/metadata roles: _fwd_st, _fwd_un.
- File-scope objects or sentinels: struct_container, union_container.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 2 `for` occurrences. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "\[\t \]0x87000000\[\t \]+\[^\n\]*btt_info" 1, { scan-assembler-times "\[\t \]0x7000000\[\t \]+\[^\n\]*btt_info" 1.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-forward-1.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 24 source lines, 613 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
