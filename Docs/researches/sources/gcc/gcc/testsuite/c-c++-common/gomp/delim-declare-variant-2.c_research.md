# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/delim-declare-variant-2.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite checks the delimited `begin/end declare variant` form, including matching and syntax pairing rules. It uses `delim-declare-variant-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `begin`, `end`. Local helper/API symbols: `foobar`, `baz`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump-times "foobar.ompvariant" 1 "original"`, `{ scan-tree-dump-not "baz.ompvariant" "original"`.

## Control Flow
Control flow is split between delimited variant regions and the later call sites that exercise them. Successful cases run host and target-side calls to prove resolution, while negative cases terminate at mismatched `begin/end` pairs.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-foffload=disable -fdump-tree-original"`. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. Variant-oriented files link front-end trait parsing with later call resolution and, in dispatch cases, device-pointer or interop argument rewriting.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection. Variant resolution is selector-heavy, so new traits or scoring changes can silently redirect calls unless these tests remain precise.

## Test/Build Signals
`dg-do` directives request `compile`. It also tracks 2 expected warnings. `dg-final` scans contribute 2 post-compile validation points. Build flags of interest: `"-foffload=disable -fdump-tree-original"`.
