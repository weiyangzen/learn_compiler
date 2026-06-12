# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-andn-iorn.c

## Purpose
This test checks optimized-tree recognition of conditional-select idioms that can be rewritten as bitwise AND-not and IOR-not operations.

## Important APIs/Data Structures
- External arrays `float a[N], b[N]; int c[N], d[N];`.
- `bar1` computes `d[i] = a[i] > b[i] ? 0 : c[i];`.
- `bar2` computes `d[i] = a[i] > b[i] ? c[i] : -1;`.

## Control Flow
- Both functions loop from `0` to `N - 1`.
- The floating comparison feeds a ternary expression that should optimize into masked bitwise forms.
- The test inspects the optimized dump, not final assembly.

## Dependencies
- `-O2 -mlsx -ftree-vectorize -fdump-tree-optimized`.
- `N` defaults to `4` unless overridden.

## Integration Points
- Middle-end pattern test for boolean-mask lowering relevant to vector select generation.
- Focuses on tree-level canonical forms `.BIT_ANDN` and `.BIT_IORN`.

## Risks
- Dump strings are internal GCC representations and may change names over time.
- The test does not directly prove a specific LSX instruction was emitted.

## Test/Build Signals
- `scan-tree-dump ".BIT_ANDN " "optimized"`.
- `scan-tree-dump ".BIT_IORN " "optimized"`.
- Compile-only.
