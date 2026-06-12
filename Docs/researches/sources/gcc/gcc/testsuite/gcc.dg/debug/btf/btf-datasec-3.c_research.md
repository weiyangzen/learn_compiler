# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-datasec-3.c

## Purpose
This file is a GCC `gcc.dg` testcase for BTF debug-type emission, record shaping, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `PR debug/112849 Test that we do not incorrectly create BTF_KIND_DATASEC entries for extern decls with no known section.`. The executable surface is concentrated in foo. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "bts_type" 3, { scan-assembler-times "bts_type: \\(BTF_KIND_VAR 'VERSION'\\)" 1, { scan-assembler-not "bts_type: \\(BTF_KIND_VAR 'ext1'\\), { scan-assembler-not "bts_type: \\(BTF_KIND_VAR 'ext2'\\).

## Important APIs/Data Structures
- Function definitions under test: foo.
- File-scope objects or sentinels: ext1, ext2.
- GCC-specific attributes exercised directly: section (".version", section (".sec_a", section (".sec_b".

## Control Flow
Control reaches the interesting behavior through foo. Visible control constructs include 2 `for` occurrences, 1 `return`. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "bts_type" 3, { scan-assembler-times "bts_type: \\(BTF_KIND_VAR 'VERSION'\\)" 1, { scan-assembler-not "bts_type: \\(BTF_KIND_VAR 'ext1'\\), { scan-assembler-not "bts_type: \\(BTF_KIND_VAR 'ext2'\\).

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-datasec-3.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Attribute-sensitive cases can change behavior when front-end metadata propagation or target hooks are adjusted. Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 28 source lines, 908 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
