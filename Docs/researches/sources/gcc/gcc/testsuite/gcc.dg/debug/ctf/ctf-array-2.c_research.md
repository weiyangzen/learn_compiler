# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-array-2.c

## Purpose
This file is a GCC `gcc.dg` testcase for CTF debug-type emission, qualifier/layout encoding, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `CTF generation for unsized arrays. Unsized arrays are encoded with a 0 for the number of elements. The type of array index is the INT type. TBD_CTF_FORMAT_OPEN_ISSUES (1) - This testcase makes a note of the case of a probable misrepresentation. See Note 1 below. In the CTF section, these types are encoded as : Variables: b1 -> 3: int [0] (size 0x0) b2 -> 5: int [0] (size 0x0) Note 1 : There is misrepresentation in that b1 and b2 are specified differently by the user. In this testcase, two CTF array records each of type int [0] is expected.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gctf -dA, dg-final: { scan-assembler-times "0x12000000\[\t \]+\[^\n\]*ctt_info" 2, { scan-assembler-times "\[\t \]0\[\t \]+\[^\n\]*cta_nelems" 2.

## Important APIs/Data Structures
- File-scope objects or sentinels: b1, b2.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 2 `for` occurrences, 1 `case`. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gctf -dA, dg-final: { scan-assembler-times "0x12000000\[\t \]+\[^\n\]*ctt_info" 2, { scan-assembler-times "\[\t \]0\[\t \]+\[^\n\]*cta_nelems" 2.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/ctf/ctf-array-2.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 30 source lines, 879 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
