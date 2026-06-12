# Research: sources/gcc/gcc/config/rl78/rl78-opts.h

## Purpose
This header defines the compact enum vocabulary used by the RL78 backend to represent CPU-generation and multiply-support option selections.

## Important APIs/Data Structures
- `enum rl78_mul_types`: `MUL_NONE`, `MUL_G13`, `MUL_G14`, `MUL_UNINIT`.
- `enum rl78_cpu_types`: `CPU_G10`, `CPU_G13`, `CPU_G14`, `CPU_UNINIT`.
- These enums are consumed by option-parsing and override logic, most visibly in `rl78_option_override` within `rl78.cc`.

## Control Flow
- No executable logic exists in this file.
- Its enumerators drive decision flow elsewhere, especially validation/defaulting of `-mcpu` and `-mmul` combinations.

## Dependencies
- Included by RL78 backend code and option-processing machinery.
- Values are semantically coupled to backend feature tests like `TARGET_G10`, `RL78_MUL_G13`, and related CPU/multiply predicates defined outside this header.

## Integration Points
- Core shared type definition for option state across the RL78 backend.
- Affects diagnostics, default selection, and hardware capability gating in `rl78.cc`.

## Risks
- Even small enum changes are ABI-neutral but behavior-critical: reordering or semantic drift could break option decoding or defaulting logic.
- `*_UNINIT` sentinels are relied upon for post-parse normalization, so removing them would require coordinated logic changes.

## Test/Build Signals
- Option-handling tests for valid/invalid `-mcpu` and `-mmul` combinations are the best signal.
- Compile-time errors would surface quickly if enum names diverge from switch statements in RL78 backend code.
