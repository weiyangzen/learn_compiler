# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sve2.def

## Purpose
This file is a declarative inventory of SVE2-related ACLE intrinsics for GCC's AArch64 backend. It does not implement parsing or code generation directly; instead, it groups builtin families by required architectural extensions and feeds those declarations into the generic SVE builtin registration machinery via repeated `DEF_SVE_FUNCTION` macro expansions.

## Important APIs/Data Structures
- `DEF_SVE_FUNCTION(NAME, SHAPE, TYPES, PREDS)` is the central declaration form. Each entry identifies the ACLE basename, the shape class that knows how to typecheck/build the function, the allowed type-suffix set, and the permitted predication suffix set.
- `REQUIRED_EXTENSIONS` is redefined several times to annotate subsequent entries with extension gates such as `sve_and_sme (AARCH64_FL_SVE2, 0)`, `nonstreaming_sve (AARCH64_FL_SVE2)`, `AARCH64_FL_SVE_AES`, `AARCH64_FL_SVE_BITPERM`, `AARCH64_FL_SVE_SHA3`, `AARCH64_FL_SVE_SM4`, and `AARCH64_FL_SVE2p1`.
- The `SHAPE` argument names higher-level builders from the shared SVE builtin framework, such as `ternary_opt_n`, `binary_long_opt_n`, `load_gather_sv_restricted`, `reduction_neonq`, `pmov_from_vector`, `select_pred`, and `clamp`.
- The `TYPES` argument references type-combination tables defined in [aarch64-sve-builtins.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.cc), such as `all_integer`, `hsd_integer`, `sd_data`, `all_pred_count`, and `all_arith`.
- The `PREDS` argument selects predication sets that are turned into suffix lists like `_m`, `_x`, `_z`, or implicit/no suffix forms by the core registration code.

## Control Flow
This file participates only through macro inclusion. The flow is:
1. [aarch64-sve-builtins.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.def) includes this file near the end of the master builtin inventory.
2. [aarch64-sve-builtins.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.cc) includes the master `.def` file while redefining macros so each `DEF_SVE_FUNCTION` line becomes a `function_group_info` initializer in `function_groups[]`.
3. `handle_arm_sve_h` iterates `function_groups[]`, and `function_builder::register_function_group` delegates to the selected shape object to instantiate concrete builtin decls across all type/group/predication combinations.
4. Later, `resolve_overloaded_builtin`, `check_builtin_call`, `gimple_fold_builtin`, and `expand_builtin` all use the instantiated metadata that started from these declarations.

## Dependencies
- Depends on the macro contract established by [aarch64-sve-builtins.def](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.def).
- Depends on function base declarations exposed by [aarch64-sve-builtins-sve2.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sve2.h), because the generated group tables reference `functions::NAME`.
- Depends on the shape implementations, type suffix tables, predication tables, and required-extension helpers in [aarch64-sve-builtins.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins.cc) and its included support headers.
- Indirectly depends on GCC's AArch64 feature flags and pragma-driven builtin registration pipeline.

## Integration Points
- Supplies the SVE2 and SVE2.1 portion of `function_groups[]`, the main arm_sve.h builtin inventory.
- Encodes which intrinsics are allowed in streaming-compatible contexts versus nonstreaming-only contexts by changing `REQUIRED_EXTENSIONS` blocks.
- Connects ACLE names like `svaba`, `svldnt1_gather`, `svaddqv`, `svclamp`, and `svpsel_lane` to shared shape handlers rather than bespoke handwritten registration logic.
- Serves as the expansion point where adding or removing a single line changes the exposed builtin surface for the frontend and later lowering stages.

## Risks
- The file is entirely declarative, so mistakes are silent until build- or call-time: a wrong `SHAPE`, `TYPES`, or `PREDS` selector can register the wrong overload family without obvious local evidence.
- The extension partitioning is subtle. Misplacing an intrinsic under `sve_and_sme`, `nonstreaming_sve`, or an auxiliary crypto/bitperm feature block can expose a builtin under the wrong architectural conditions.
- The declarations rely on consistent names across multiple files. A mismatch between an entry here and an `extern const function_base *const` declaration in the header will fail during compilation.
- SVE2.1 additions mix classic scalable-vector operations with Neon-Q style reductions and tuple loads/stores; incorrect shape selection there can break overload resolution or ABI expectations.

## Test/Build Signals
- Build-time signal comes first: this file is compiled only through macro inclusion, so syntax errors or name mismatches will surface while building `aarch64-sve-builtins.cc`.
- Registration correctness is exercised when `handle_arm_sve_h` constructs builtin decls and when frontends parse `arm_sve.h` intrinsics.
- Semantic problems show up in overload resolution and extension checks, particularly through `resolve_overloaded_builtin` and `check_builtin_call`.
- Backend integration is exercised when calls lower through `gimple_fold_builtin` and `expand_builtin`; wrong shape/type declarations typically appear as failed assertions, unsupported operand combinations, or incorrect instruction selection.
