# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.def

## Purpose
This file is the master macro DSL for GCC's AArch64 SVE builtin system. It defines the common type, mode, and group taxonomies used across SVE, SVE2, and SME builtin inventories, and it includes the subordinate builtin lists that populate the final registration tables.

## Important APIs/Data Structures
- Macro defaults such as `DEF_SVE_MODE`, `DEF_SVE_TYPE`, `DEF_SVE_TYPE_SUFFIX`, `DEF_SME_ZA_SUFFIX`, `DEF_SVE_GROUP_SUFFIX`, `DEF_SVE_FUNCTION_GS_FPM`, `DEF_SVE_FUNCTION_GS`, `DEF_SVE_NEON_TYPE_SUFFIX`, and `DEF_SVE_FUNCTION` let the same file be included multiple times under different macro redefinitions.
- `DEF_SVE_MODE(...)` entries define addressing/displacement suffix families like `index`, `offset`, `u32base_s32index`, `u64base_u64offset`, and `vnum`.
- `DEF_SVE_TYPE(...)` entries define the base ACLE/ABI vector and predicate types, including `svbool_t`, `svcount_t`, integer, float, bfloat16, and mfloat8 types.
- `DEF_SVE_TYPE_SUFFIX(...)` and `DEF_SVE_NEON_TYPE_SUFFIX(...)` define suffix metadata such as `_s32`, `_u64`, `_bf16`, `_mf8`, including machine modes and Neon bridge type tags.
- `DEF_SME_ZA_SUFFIX(...)` defines ZA tile suffixes used by SME-related builtins.
- `DEF_SVE_GROUP_SUFFIX(...)` defines tuple/group suffixes such as `x2`, `x3`, `x4`, `vg2`, and `vg4x4`.
- The final `#include "aarch64-sve-builtins-base.def"` and `#include "aarch64-sve-builtins-sve2.def"` splice in the actual builtin inventories after the shared taxonomy is established.

## Control Flow
This file is not compiled directly; it is reinterpreted by includers:
1. [aarch64-sve-builtins.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.cc) includes it several times with different macro definitions to build `vector_types[]`, `mode_suffixes[]`, `type_suffixes[]`, `group_suffixes[]`, and `function_groups[]`.
2. During those inclusions, the mode/type/group declarations here become static metadata tables.
3. The trailing includes pull in baseline SVE builtin entries and SVE2 builtin entries, so the master file becomes the single source for the arm_sve.h function inventory.
4. `handle_arm_sve_h()` later iterates the resulting `function_groups[]` table and registers concrete decls via `function_builder`.

## Dependencies
- Depends on the includer to define the `DEF_*` macros that determine what this file emits on a given pass.
- Includes [aarch64-sve-builtins-sve2.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sve2.def), making that file part of the master arm_sve.h builtin inventory.
- Consumed primarily by [aarch64-sve-builtins.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.cc), which provides the enum/value context, array storage, and registration logic that give these declarations meaning.
- Its suffix/type definitions must align with shape logic and `function_base` implementations elsewhere in the AArch64 SVE backend.

## Integration Points
- Serves as the schema root for all scalable SVE builtin metadata shared by baseline SVE and SVE2.
- Establishes the ACLE-to-ABI type naming and mode conventions used by mangling, overload resolution, tuple construction, and expansion.
- Centralizes reusable suffix/group/addressing domains so individual builtin inventory files can remain compact and declarative.
- Provides the documented taxonomy split between baseline SVE, SVE2, and SME in its opening comment, which helps maintainers decide where new intrinsics belong.

## Risks
- Because the file is macro-driven and reused in many passes, a change can have non-obvious effects on several unrelated tables at once.
- Mode/type suffix definitions are foundational. A mistake here propagates into overload selection, type registration, mangling, tuple layout, and instruction expansion.
- The taxonomy comment is a maintenance contract. If new intrinsics are placed in the wrong subordinate `.def` file, the split between SVE, SVE2, and SME becomes harder to reason about.
- The master file currently includes baseline and SVE2 inventories but not SME inventory; maintainers must understand that distinction or they may expect all related builtins to appear here.

## Test/Build Signals
- Macro-expansion health is the first signal: syntax errors or malformed `DEF_*` usage will fail while compiling [aarch64-sve-builtins.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.cc).
- Type and suffix correctness is exercised when `register_builtin_types()` and `handle_arm_sve_h()` construct ACLE/ABI types and builtin decls.
- Inventory correctness is exercised by frontend parsing of `arm_sve.h` names and by backend lowering of calls that rely on the generated `function_groups[]` metadata.
- Because this file feeds many static tables, regressions often surface broadly as compile failures, overload mismatches, bad diagnostics, or incorrect target-feature exposure rather than as localized runtime bugs.
