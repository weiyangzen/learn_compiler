# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-decl-tag-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for CTF debug-type emission, qualifier/layout encoding, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Expect 5 CTF types: int, struct, void, int , void (int , int).`. The executable surface is concentrated in foo. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gctf -dA, dg-final: { scan-assembler-times "ctt_info" 5, { scan-assembler-not "\[\t \]0x3c*\[\t \]+\[^\n\]*ctt_info, { scan-assembler-not "\[\t \]0x3e*\[\t \]+\[^\n\]*ctt_info.

## Important APIs/Data Structures
- Function definitions under test: foo.
- `struct` types with observable layout/metadata roles: S.
- File-scope objects or sentinels: emitted, ptr.
- GCC-specific attributes exercised directly: btf_decl_tag ("some_tag", btf_decl_tag ("_b", btf_decl_tag ("__func", btf_decl_tag ("w".

## Control Flow
Control reaches the interesting behavior through foo. Visible control constructs include 1 `for`. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gctf -dA, dg-final: { scan-assembler-times "ctt_info" 5, { scan-assembler-not "\[\t \]0x3c*\[\t \]+\[^\n\]*ctt_info, { scan-assembler-not "\[\t \]0x3e*\[\t \]+\[^\n\]*ctt_info.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-decl-tag-1.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Attribute-sensitive cases can change behavior when front-end metadata propagation or target hooks are adjusted. Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 31 source lines, 891 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
