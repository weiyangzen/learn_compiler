# Research: sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-typedef-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for BTF debug-type emission, record shaping, and assembler-level metadata validation. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Test BTF generation for BTF_KIND_TYPEDEF records. 7 typedef records are expected. We expect the following types (among others): [1] int 'int' size=4 offset=0 bits=32 SIGNED [2] typedef 'my_int' type=1 [3] typedef 'foo_int' type=1 [4] typedef 'bar_int' type=1 .. [6] typedef 'CBAR' type=5 .. [8] typedef 'CBARP' type=7 [9] struct '_node' size=16 .. [11] typedef 'node_t' type=9 [12] struct '_arena' .. [15] typedef 'arena_t' type=12 [16] var 'a' type=2 linkage=1 (global) [17] var 'suitcase' type=15 linkage=1 (global) [18] var 'b' type=3 linkage=1 (global) [19] var 'c' type=4 linkage=1 (global) [20] var 'd' type=11 linkage=1 (global) [21] var 'destination' type=6 linkage=1 (global) [22] var 'ticket' type=8 linkage=1 (global) Note that the order of the variables is not guaranteed, so we do not check particular variables have exactly the right typedef. Instead, we check: 1. 7 typedef records are generated, along with the correct strings for them. 2. There is one variable pointing to each typedef.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "\[\t \]0x8000000\[\t \]+\[^\n\]*btt_info" 7, { scan-assembler-times "ascii \"my_int.0\"\[\t \]+\[^\n\]*btf_string" 1, { scan-assembler-times "ascii \"foo_int.0\"\[\t \]+\[^\n\]*btf_string" 1, { scan-assembler-times "ascii \"bar_int.0\"\[\t \]+\[^\n\]*btf_string" 1, { scan-assembler-times "ascii \"CBAR.0\"\[\t \]+\[^\n\]*btf_string" 1, { scan-assembler-times "ascii \"CBARP.0\"\[\t \]+\[^\n\]*btf_string" 1, and 9 more.

## Important APIs/Data Structures
- Typedef names that carry layout or debug-info expectations: my_int, foo_int, bar_int, CBAR, CBARP, name_off, and 1 more.
- `struct` types with observable layout/metadata roles: _node, _arena.
- File-scope objects or sentinels: a, b, c, d, destination, ticket, and 1 more.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 2 `for` occurrences. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -O0 -gbtf -dA, dg-final: { scan-assembler-times "\[\t \]0x8000000\[\t \]+\[^\n\]*btt_info" 7, { scan-assembler-times "ascii \"my_int.0\"\[\t \]+\[^\n\]*btf_string" 1, { scan-assembler-times "ascii \"foo_int.0\"\[\t \]+\[^\n\]*btf_string" 1, { scan-assembler-times "ascii \"bar_int.0\"\[\t \]+\[^\n\]*btf_string" 1, { scan-assembler-times "ascii \"CBAR.0\"\[\t \]+\[^\n\]*btf_string" 1, { scan-assembler-times "ascii \"CBARP.0\"\[\t \]+\[^\n\]*btf_string" 1, and 9 more.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. Debug-format tests integrate front-end type construction with late emission into assembler annotations, then verify the text form of those records with scan directives. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/debug/btf/btf-typedef-1.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Debug-format scans are fragile against harmless record reordering, canonicalization changes, or assembler pretty-print differences.

## Test/Build Signals
Build/test signal summary: 82 source lines, 3295 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
