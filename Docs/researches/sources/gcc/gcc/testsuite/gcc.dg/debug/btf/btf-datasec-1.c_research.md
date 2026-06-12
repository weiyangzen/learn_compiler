# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-datasec-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for BTF debug-type emission, record shaping, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Check for two DATASEC entries with vlen 3, and one with vlen 1.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gbtf -dA, dg-additional-options: -msdata=none" { target { { powerpc*-*-*, -msmall-data-limit=0" { target { riscv*-*-*, dg-final: { scan-assembler-times "0xf000003\[\t \]+\[^\n\]*btt_info" 2, { scan-assembler-times "0xf000001\[\t \]+\[^\n\]*btt_info" 1, { scan-assembler-times "0\[\t \]+\[^\n\]*bts_offset" 7 { target { ! bpf-*-*, { scan-assembler-times ".4byte\[\t \]\[a-e\]\[\t \]+\[^\n\]*bts_offset" 5 { target bpf-*-*, { scan-assembler-times "my_cstruct\[\t \]+\[^\n\]*bts_offset" 1 { target bpf-*-*, { scan-assembler-times "bigarr\[\t \]+\[^\n\]*bts_offset" 1 { target bpf-*-*, and 3 more.

## Important APIs/Data Structures
- `struct` types with observable layout/metadata roles: c_struct.
- File-scope objects or sentinels: a, b, c, d, e, bigarr, and 1 more.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 4 `for` occurrences. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gbtf -dA, dg-additional-options: -msdata=none" { target { { powerpc*-*-*, -msmall-data-limit=0" { target { riscv*-*-*, dg-final: { scan-assembler-times "0xf000003\[\t \]+\[^\n\]*btt_info" 2, { scan-assembler-times "0xf000001\[\t \]+\[^\n\]*btt_info" 1, { scan-assembler-times "0\[\t \]+\[^\n\]*bts_offset" 7 { target { ! bpf-*-*, { scan-assembler-times ".4byte\[\t \]\[a-e\]\[\t \]+\[^\n\]*bts_offset" 5 { target bpf-*-*, { scan-assembler-times "my_cstruct\[\t \]+\[^\n\]*bts_offset" 1 { target bpf-*-*, { scan-assembler-times "bigarr\[\t \]+\[^\n\]*bts_offset" 1 { target bpf-*-*, and 3 more.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-datasec-1.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 51 source lines, 1861 bytes, 4 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
