# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/struct/mask_struct_load_noseg_run-3.c

## Purpose
This file reuses the corresponding masked segmented-load runtime test while forcing `-mno-autovec-segment`. Its role is to prove that disabling segmented autovectorization does not change program semantics.

## Important APIs/Data Structures
It introduces no new symbols of its own. The only substantive API choice is the include of the already-built runtime wrapper plus the additional `-mno-autovec-segment` option.

## Control Flow
No new control flow is introduced here; the included runtime wrapper still allocates arrays, initializes masks and source data, calls the generated functions, and validates every output element.

## Dependencies
Its only local dependency is the sibling runtime wrapper named in the `#include` directive: `mask_struct_load_run-3.c`. The DejaGNU option set is what differentiates this file from the segmented version.

## Integration Points
This wrapper is the “same semantics, different lowering policy” partner of the segmented runtime test. It fits the broader testsuite pattern where `noseg` files validate the fallback path.

## Risks
Because it inherits everything from another file, its only local risk is option drift: if the base runtime wrapper changes target assumptions or helper macro names, this file follows silently.

## Test/Build Signals
Key signals are `dg-do run { target { riscv_v`, `-mrvv-vector-bits=scalable -fno-vect-cost-model -mno-autovec-segment`; the critical distinction is the explicit `-mno-autovec-segment` build flag.
