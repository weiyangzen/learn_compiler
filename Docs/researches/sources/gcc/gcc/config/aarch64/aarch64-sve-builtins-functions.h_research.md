# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-functions.h

## Purpose
This header provides the reusable implementation toolkit for AArch64 SVE builtin semantics. It defines wrapper templates, helper base classes, and expansion patterns that concrete builtin implementations use to describe call properties, memory access shape, tuple behavior, RTL-code mapping, UNSPEC mapping, reductions, permutations, conversions, and while-style predicate generation.

## Important APIs/data structures
- Wrapper templates:
  - `quiet<T>` suppresses side-effect properties for floating-point-capable functions that should be treated as exception-free.
  - `add_call_properties<T, PROPERTIES>` augments a base implementation with flags such as `CP_READ_ZA`, `CP_WRITE_ZA`, `CP_READ_ZT0`, or `CP_WRITE_ZT0`.
  - Aliases like `read_write_za`, `write_za`, `read_zt0`, and `write_zt0` encode common SME/ZA property combinations.
- Structural base classes:
  - `multi_vector_function` and `full_width_access` handle tuple-width-sensitive operations and memory vector modes.
  - `extending_load` and `truncating_store` encode memory element type conversion rules.
  - `rtx_code_function_base`, `rtx_code_function`, and `rtx_code_function_rotated` describe operations that can be expressed through generic RTL codes.
  - `unspec_based_function_base` and its derivatives cover operations selected by target-specific UNSPEC values.
  - `fixed_insn_function`, `permute`, `binary_permute`, `multireg_permute`, `integer_conversion`, `reduction`, `shift_wide`, `unary_count`, and `while_comparison` capture recurring SVE builtin patterns.
- Key metadata fields include:
  - `m_vectors_per_tuple`,
  - memory-type and suffix selectors,
  - per-signedness UNSPEC values,
  - per-operation `rtx_code`,
  - merge/rotation-sensitive operand conventions.
- Helper macros:
  - `CODE_FOR_MODE0`, `CODE_FOR_MODE1`, and `QUIET_CODE_FOR_MODE0` turn code-generator selectors into `function_base` classes parameterized by vector mode.
  - `FUNCTION` and `NEON_SVE_BRIDGE_FUNCTION` synthesize static implementation objects and publish registry pointers into the expected namespaces.

## Control flow
- Concrete builtin implementations derive from these classes and usually only provide constructor parameters, relying on inherited `expand`, `call_properties`, `memory_scalar_type`, or `memory_vector_mode` behavior.
- Expansion flow is pattern-driven:
  - `rtx_code_function*` variants route through `function_expander::map_to_rtx_codes`,
  - `unspec_based_function*` variants route through `map_to_unspecs` or exact target code selectors,
  - `fixed_insn_function` dispatches directly to a preselected `insn_code`,
  - `permute` helpers optionally fold into `VEC_PERM_EXPR`,
  - `while_comparison` chooses among x2, count, or standard while-pattern selectors based on suffix metadata.
- Some classes normalize argument order before expansion, especially rotated or fused multiply-add style helpers, so the machine description sees operands in GCC’s preferred order.
- The file itself does not enumerate builtins; instead, it supplies the generic behavior that `aarch64-sve-builtins-base.cc` instantiates for specific names.

## Dependencies
- Assumes the surrounding SVE builtin framework provides `function_base`, `function_instance`, `function_expander`, suffix tables, `CP_*` property flags, target hooks, and selectors such as `code_for_aarch64_sve`, `code_for_aarch64_pred`, `targetm.array_mode`, and `aarch64_sve_data_mode`.
- Depends on GCC RTL concepts like `machine_mode`, `insn_code`, `rtx_code`, and vector mode helpers such as `GET_MODE_NUNITS`, `GET_MODE_UNIT_BITSIZE`, and `GET_MODE_INNER`.
- Tightly coupled to AArch64-specific UNSPEC enumerators and backend pattern generators, including SVE and SME forms.
- Its `FUNCTION` macros define symbols expected by [`aarch64-sve-builtins-base.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.h) and are exercised heavily by [`aarch64-sve-builtins-base.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-base.cc).

## Integration points
- Serves as the foundational library for concrete builtin binding in `base.cc`; many `FUNCTION(...)` entries there instantiate classes from this header directly, such as `rtx_code_function`, `unspec_based_function`, `cond_or_uncond_unspec_function`, `shift_wide`, `reduction`, and `fixed_insn_function`.
- Bridges GCC middle-end abstractions with AArch64 backend pattern selection by encapsulating common lowering rules in one place.
- Supports both SVE and SME-oriented operations, including ZA state access wrappers, which means the same framework can back newer matrix or streaming-related intrinsics.
- The generated symbols emitted by `FUNCTION` and `NEON_SVE_BRIDGE_FUNCTION` macros are part of the public local registry consumed through `base.h`.

## Risks
- This header defines many generic behaviors that can affect large builtin families simultaneously. A bug in a helper like `unspec_based_function_base`, `rtx_code_function_rotated`, or `while_comparison` can miscompile numerous intrinsics at once.
- Template and macro indirection reduces local readability. Reviewers must mentally expand several layers to understand what a concrete builtin instance will do.
- Operand-rotation and suffix-index parameters are error-prone. Passing the wrong suffix index or rotation count can silently choose the wrong vector mode or instruction encoding.
- Property wrappers like `quiet` and `add_call_properties` affect optimization and side-effect reasoning. Incorrect flags could lead to invalid motion, elimination, or missed hazard tracking around ZA/ZT0/FFR state.

## Test/build signals
- Compilation of this header is validated indirectly by any translation unit that instantiates its templates and macros, especially `aarch64-sve-builtins-base.cc`.
- Strong build signals include successful template instantiation, correct resolution of target code selector function signatures, and absence of namespace/symbol mismatches for generated registry entries.
- Behavioral coverage should come from intrinsic tests that span:
  - arithmetic/logical builtins using `rtx_code_function`,
  - irregular UNSPEC-based builtins,
  - tuple/multivector loads and stores,
  - reductions and permutation folds,
  - while-predicate generation and ZA/SME stateful operations.
- There are no direct tests in the file, so regressions are likely to show up as widespread backend failures or subtle codegen changes across multiple intrinsic families.
