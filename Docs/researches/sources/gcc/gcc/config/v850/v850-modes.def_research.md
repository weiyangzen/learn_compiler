# Research: sources/gcc/gcc/config/v850/v850-modes.def

## Purpose
This file extends GCC’s machine-mode table with V850-specific condition-code modes used by the backend to represent distinct integer and floating-point comparison result states.

## Important APIs/Data Structures
- It defines eight condition-code modes through `CC_MODE(...)`:
  - `CCZ`
  - `CCNZ`
  - `CC_FPU_LT`
  - `CC_FPU_LE`
  - `CC_FPU_GT`
  - `CC_FPU_GE`
  - `CC_FPU_EQ`
  - `CC_FPU_NE`
- No functions or structs are declared; the file contributes mode definitions to GCC’s generated mode infrastructure.

## Control Flow
There is no runtime control flow. During GCC build generation, the `CC_MODE` entries are consumed by mode-generation machinery, which emits the enums and tables the V850 backend later uses when selecting or testing condition codes.

## Dependencies
- Depends on GCC’s mode-definition processing pipeline and on V850 backend logic that refers to these mode names.
- The names imply coupling to compare-selection code such as `v850_select_cc_mode` and floating-point comparison helpers declared in `v850-protos.h`.

## Integration Points
- These modes are part of the ABI between declarative backend descriptions and C++ backend logic.
- Integer-specialized modes `CCZ` and `CCNZ` likely distinguish zero/nonzero style comparisons, while the `CC_FPU_*` modes give the backend finer-grained floating-point comparison tracking.

## Risks
- Mode-name changes are high risk because they affect generated headers and any backend pattern or helper that references them.
- The file is short, so omissions are easy to miss until a later compile stage tries to use an undefined mode.

## Test/Build Signals
- GCC target build generation is the first signal: mode processing must succeed.
- Backend compare/branch tests, especially floating-point ones, are the main runtime signal because these modes exist specifically to support comparison lowering.
