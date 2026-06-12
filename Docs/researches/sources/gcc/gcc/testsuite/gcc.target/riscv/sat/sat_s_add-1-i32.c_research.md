# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_s_add-1-i32.c

## Purpose
This compile-only testsuite source instantiates `SAT_S_ADD_FMT_1` for the 32-bit signed add case and checks whether GCC recognizes the source idiom as saturating addition during optimization. The file exists to cover one source formulation, not to exercise runtime behavior.

## Important APIs/Data Structures
The only explicit API dependency is `#include "sat_arith.h"`, which expands `SAT_S_ADD_FMT_1(int32_t, uint32_t, INT32_MIN, INT32_MAX)` into one or more `noinline` helpers. There are no local structs or functions beyond what the macro generates.

## Control Flow
Control flow is macro-defined. The instantiated helper computes signed saturating addition using the specific format encoded by the chosen macro family, and the test relies on GCC folding that implementation into the `.SAT_ADD` internal form during optimization.

## Dependencies
The source depends on `sat_arith.h` for the helper definition and on DejaGNU compile directives to request `-fdump-tree-optimized` on `rv64gc`. It also depends on the signed min/max constants passed into the macro because those bounds define the saturation interval the optimizer must preserve.

## Integration Points
This file integrates with GCC middle-end optimization validation rather than target-specific intrinsics. Its output is inspected through tree-dump scanning, so it participates in the scalar saturation recognition pipeline used by the RISC-V testsuite.

## Risks
If the macro expansion changes shape, GCC may stop recognizing the pattern even if the helper still computes the same result. Because the test is compile-only, it would not catch a semantic bug that still happened to produce the expected `.SAT_ADD` marker count.

## Test/Build Signals
The file is compiled with `-march=rv64gc -mabi=lp64d -fdump-tree-optimized`. It requires exactly one `.SAT_ADD` occurrence in the optimized dump and also checks the assembly does not contain unexpected local labels matching `\.L[0-9]+`. Relevant directives: /* { dg-do compile } */; /* { dg-final { scan-tree-dump-times ".SAT_ADD " 1 "optimized" } } */; /* { dg-final { scan-assembler-not "\.L\[0-9\]+" } } */.

