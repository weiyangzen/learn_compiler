# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.def

## Purpose
This file is the builtin inventory for the local AArch64 SVE base layer. Rather than implementing behavior directly, it enumerates supported builtin names and maps each one to a shape category, operand/type family, predication flavor, and required architectural feature set. It is a declarative registry that feeds macro-driven builtin generation elsewhere in the SVE builtin subsystem.

## Important APIs/data structures
- The central API is the repeated macro form `DEF_SVE_FUNCTION (name, shape, types, predication)`.
- `DEF_SVE_FUNCTION_GS` is used for special grouped or overloaded cases such as `svreinterpret`.
- `REQUIRED_EXTENSIONS` gates blocks of declarations by architectural capability, e.g. `ssve (0)`, `nonstreaming_sve (0)`, `ssve (AARCH64_FL_BF16)`, `ssve (AARCH64_FL_I8MM)`, and `nonstreaming_sve (AARCH64_FL_F64MM)`.
- Shape tags such as `binary_opt_n`, `reduction_wide`, `load_gather_sv`, `ternary_lane_rotate`, `inc_dec_pred`, `pattern_pred`, and `compare_scalar` act like compact descriptors of signature and lowering strategy.
- Type group tags such as `all_arith`, `all_integer`, `hs_float`, `sd_integer`, `while`, `reinterpret`, `cvt_bfloat`, and `inc_dec_n` constrain overload families.
- Predication tags such as `mxz`, `implicit`, `none`, `z`, `mx`, `mz`, `z_or_none`, and `mxz_or_none` describe which ACLE predication variants exist for a family.

## Control flow
- Preprocessor state establishes a `REQUIRED_EXTENSIONS` value for a capability block.
- Within each block, every `DEF_SVE_FUNCTION` invocation contributes one builtin family/overload specification to the surrounding macro consumer.
- The file proceeds in phases:
  - a large baseline `ssve (0)` block covers core SVE ACLE operations,
  - a `nonstreaming_sve (0)` block adds non-streaming-only features such as `svadda`, gather forms, first-fault loads, FFR operations, scatter forms, and TMAD/TSMUL/TSSEL support,
  - smaller extension-gated blocks add BF16, I8MM, F32MM, and F64MM-specific builtins.
- The file itself has no executable control flow; its effect depends on which macro definitions are active in the includer.

## Dependencies
- The top comment explicitly points readers to the organization rules in `aarch64-sve-builtins.def`, so this file depends on the macro protocol defined by the broader SVE builtin generation framework.
- Requires the includer to define `DEF_SVE_FUNCTION`, `DEF_SVE_FUNCTION_GS`, and to interpret shape/type/predication tokens.
- Depends on extension constants such as `AARCH64_FL_BF16`, `AARCH64_FL_I8MM`, `AARCH64_FL_F32MM`, and `AARCH64_FL_F64MM`.
- Its entries must align with implementation symbols exposed by [`aarch64-sve-builtins-base.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.h) and instantiated in [`aarch64-sve-builtins-base.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.cc).

## Integration points
- This file is the declarative side of the base builtin layer. The implementation side lives in `aarch64-sve-builtins-base.cc`, where names like `svadd`, `svld1`, and `svwhilelt` are bound to `function_base` objects.
- The shape names implicitly integrate with `aarch64-sve-builtins-shapes.h` and the code that expands macro entries into concrete overloaded builtin declarations and resolvers.
- The exported symbol list in `aarch64-sve-builtins-base.h` should correspond to the builtin families that need implementation objects.
- Feature-gated sections integrate with target feature checking so unavailable ISA extensions do not expose unsupported intrinsics.

## Risks
- The file is macro-driven and lacks local type checking. A typo in a shape tag, type family, predication token, or feature gate can compile incorrectly only after macro expansion in another context.
- Name-to-implementation drift is a key risk. Adding or renaming a builtin here without a corresponding `functions::*` symbol and `FUNCTION(...)` binding can leave the generated registry inconsistent.
- Feature partitioning is easy to get wrong. Placing a builtin in the wrong `REQUIRED_EXTENSIONS` block would expose it under unsupported hardware capabilities or hide it from valid targets.
- Duplicate family names with different shapes are intentional for overload sets, but that makes accidental duplicate or missing entries harder to spot in review.

## Test/build signals
- The strongest build signal is successful preprocessing/compilation in every include context that consumes this `.def` file.
- Another build signal is successful resolution of every declared builtin family against downstream implementation tables and overload machinery.
- Behavioral confidence depends on target tests that verify:
  - expected ACLE names are present,
  - overload sets match the intended shapes and type families,
  - feature-gated builtins appear only when the relevant architectural flags are enabled.
- There are no inline tests here; breakage is likely to surface during generated builtin table construction or target intrinsic tests.
