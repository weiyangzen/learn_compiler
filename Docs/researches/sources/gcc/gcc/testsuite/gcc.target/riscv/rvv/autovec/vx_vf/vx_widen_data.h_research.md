# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_widen_data.h
## Purpose
This header defines the concrete data layouts and fixed test vectors used by the listed widening `vx_vf` runtime tests. It is the data side of the widening harness: the `.c` wrappers choose one of its struct families and variable arrays, and the run headers iterate over those records.

## Important APIs/Data Structures
Important macros include the `DEF_BINARY_WIDEN_STRUCT_{0,1}_*` and `DEF_TERNARY_WIDEN_STRUCT_{0,1}_*` naming, type, declaration, and variable helpers. `N` is fixed at 16, which defines the lane count used by the stored `vs2`, `vd`, and `expect` arrays in each record. The generated structs encode operand layout differences between `vx` and `wx` forms by changing whether `vs2` is narrow or already wide, while preserving a common `rs1`, `expect`, and destination scratch area contract.

## Control Flow
At preprocessing time the header expands a set of struct definitions and variable declarations for each supported widening operation and type pairing in this subset. The resulting arrays become `TEST_DATA` in the wrapper `.c` files, and the shared run headers iterate over them record by record. There is no executable control flow here, but the field order is itself part of the control contract because the run headers index into those fields by name.

## Dependencies
The header is intentionally paired with the listed widening kernel and run headers; together they form the complete widening test harness in this subset.

## Integration Points
This header integrates directly with `vx_widen.h`, `vx_widen_vx_run.h`, `vx_widen_wx_run.h`, and the specific widening wrapper sources in the same directory. Its struct and variable naming macros are intentionally parallel to the code-generation macros so that wrappers can select both behavior and dataset with the same `WT`/`NT`/`NAME` tokens.

## Risks
Because the datasets are macro-generated and repetitive, it is easy for a single bad expected value or mismatched field type to poison multiple tests while still looking mechanically consistent. The fixed `N=16` contract is assumed by the runners; changing it without synchronized updates would invalidate the comparison loops. The header is large and declarative, so accidental divergence between a type macro and the actual literal data it initializes is a practical maintenance risk.

## Test/Build Signals
This header contributes no standalone build target, but the runtime widening tests depend on it for both successful compilation and correct pass/fail behavior. A broken declaration here usually surfaces as either compile-time type mismatch in the wrappers or runtime abort in the shared comparison loop.
