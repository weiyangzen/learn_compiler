# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_vwmaccu-run-1-u64.c
## Purpose
This file is a runtime widening RVV test for `wmacc`, widening from `uint32_t` inputs to `uint64_t` results. Its role is to bind a widening template, select the matching dataset layout, and hand control to a shared runner that checks lane-wise results.

## Important APIs/Data Structures
The type contract is `WT=uint64_t` for destination lanes and `NT=uint32_t` for source lanes or scalar inputs. `TEST_DATA=DEF_BINARY_WIDEN_STRUCT_0_VAR_WRAP(WT, NT, NAME)` and `DATA_TYPE=DEF_BINARY_WIDEN_STRUCT_0_TYPE_WRAP(WT, NT, NAME)` choose the concrete array of test structs and the struct layout used by the runner. `DEF_VX_WIDEN_TERNARY_CASE_0_WRAP(WT, NT, +, *, NAME)` instantiates the widening kernel. The included runner `"vx_widen_vx_run.h"` determines whether the second vector operand is narrow (`vx`) or already wide (`wx`) when it loads `vs2` from the selected struct fields.

## Control Flow
Macro expansion first defines the widening kernel and names the dataset for this operation. The shared `main` function from the included runner iterates over every dataset record, extracts `vs2`, `rs1`, `expect`, and `vd`, then calls `TEST_RUN`. After the call, the runner compares each `vd` lane against `expect` and aborts on the first mismatch.

## Dependencies
The DejaGNU driver line is `/* { dg-do run { target { riscv_v } } } */`. Key test options or gating are carried by `/* { dg-additional-options "-std=c99 --param=gpr2vr-cost=0" } */`. Source-level dependencies are the included headers `"vx_widen.h"`, `"vx_widen_data.h"`, `"vx_widen_vx_run.h"`. Unlike the unlisted `vx_binary` and `vx_ternary` helpers, the widening helper headers used here are part of this work item, so their contracts can be traced directly across this subset.

## Integration Points
This source is one specialization inside the `vx_vf` widening subfamily, which uses shared listed helper headers to cover both vector-scalar (`vx`) and wide-vector-scalar (`wx`) forms. It validates that GCC preserves widening semantics at run time, not merely that it emits some vector code.

## Risks
The real arithmetic body and the concrete test vectors come from helper headers, so this source is sensitive to changes in those macro interfaces. Only one widening combination is covered here; regressions in other width pairs would have to be caught by sibling files. Because correctness is checked by exact equality, any future extension to floating-point widening would need to consider rounding behavior explicitly rather than reusing this integer-style comparison blindly.

## Test/Build Signals
`/* { dg-do run { target { riscv_v } } } */` requires runtime execution on RVV targets. `/* { dg-additional-options "-std=c99 --param=gpr2vr-cost=0" } */` keeps the vector cost low for this autovec scenario. The test passes only if all generated lane values match the baked expected arrays inside the selected widening dataset.
