# Research: sources/gcc/gcc/config/arm/arm-builtins.h

## Purpose
This header is the shared declaration point for ARM builtin resolution metadata. It gives the C/C++ ARM frontend code and the MVE/CDE builtin machinery a common vocabulary for resolver selection, argument handling, and SIMD type description.

## Important APIs/data structures
- `enum resolver_ident` classifies builtin families into CDE, MVE, or no special resolver.
- `arm_describe_resolver(tree)`, `arm_cde_end_args(tree)`, and `arm_general_gimple_fold_builtin(unsigned int, gcall *)` are the cross-file entry points used by frontend and folding code.
- `enum arm_simd_type` is generated from `arm-simd-builtin-types.def`, so the enum stays aligned with the builtin type table.
- `enum arm_type_qualifiers` encodes ABI- and lowering-relevant properties such as immediates, mapped modes, pointer forms, lane indices, polynomial types, and predicates.
- `struct arm_simd_type_info` binds the internal name, mangling name, GCC `tree` nodes, element type, machine mode, and qualifiers for each SIMD type.

## Control flow
There is no executable control flow here; the file shapes control flow elsewhere by driving resolver dispatch and builtin signature construction. In practice, frontend code calls `arm_describe_resolver`, then uses the declared helper set to choose resolution and folding paths.

## Dependencies
- GCC internal IR types: `tree`, `gimple`, `machine_mode`.
- Generated definitions from `arm-simd-builtin-types.def`.
- External definition of `arm_simd_types[]`, which must stay consistent with the enum order.

## Integration points
- Included by ARM frontend code such as `arm-c.cc`.
- Consumed by MVE builtin builders/resolvers to interpret qualifiers and mode mappings.
- Acts as the declaration boundary between target-specific type registration and frontend call resolution.

## Risks
- The `arm_simd_type` enum and `arm_simd_types[]` table must remain in lockstep; drift would silently corrupt type lookup.
- Qualifier bits encode multiple semantic dimensions, so accidental bit reuse would be hard to debug.
- Resolver classification is coarse; adding new builtin families requires coordinated updates in multiple translation units.

## Test/build signals
- This header is compile-time glue, so failures usually surface as missing declarations, enum/table mismatches, or wrong builtin signatures during ARM target builds.
- Any MVE/CDE builtin regression tests that exercise overload resolution or SIMD type registration implicitly validate this contract.
