# Research: sources/gcc/gcc/config/i386/i386-options.h

## Purpose
This header exposes the externally consumed option-management API and global option state for the x86 backend. It is the public declaration surface for the implementation in `i386-options.cc`.

## Important APIs/data structures
- `ix86_omp_device_kind_arch_isa(...)`: OpenMP trait query helper for x86 device kind/arch/ISA checks.
- `ix86_target_string(...)`: formats effective target options into a printable `-m...` string.
- Global state exports:
  `ix86_schedule`, `ix86_tune`, `ix86_arch`, `ix86_prefetch_sse`, `ix86_tune_cost`, `ix86_tune_defaulted`, `ix86_arch_specified`, stack-boundary globals, and deferred ISA values.
- Option lifecycle hooks:
  `ix86_option_override()`, `ix86_override_options_after_change()`, and `ix86_offload_options()`.
- Function-specific target state hooks:
  `ix86_function_specific_save`, `ix86_function_specific_restore`, `ix86_function_specific_post_stream_in`, `ix86_function_specific_print`, and `ix86_set_current_function`.
- Function/clone helpers:
  `ix86_function_naked(...)` and `ix86_simd_clone_adjust(...)`.
- Veclib integration:
  `ix86_veclib_handler` plus concrete handlers `ix86_veclibabi_svml`, `ix86_veclibabi_acml`, and `ix86_veclibabi_aocl`.
- `enum ix86_function_specific_strings`: indexes the string slots used while parsing function-specific `arch=` and `tune=` attributes.
- `stringop_alg_names[]`: extern string table for memcpy/memset strategy parsing.
- `ix86_gnu_attribute_table`: exported attribute registration block.

## Control flow
- This file has no executable logic; its control-flow role is architectural.
- Other x86 backend files include it to call into `i386-options.cc` for option override, function-entry retargeting, or attribute validation.
- Frontend or target code reaches `ix86_valid_target_attribute_p(...)` through declarations here when resolving x86-specific `target(...)` attributes.

## Dependencies
- Depends on GCC core types already being visible: `HOST_WIDE_INT`, `tree`, `combined_fn`, `FILE`, `gcc_options`, `cl_target_option`, `cgraph_node`, and x86 enums such as `processor_type`, `attr_cpu`, `fpmath_unit`, and `prefer_vector_width`.
- Couples directly to the x86 cost-model type `processor_costs` and GCC attribute infrastructure via `scoped_attribute_specs`.

## Integration points
- Serves as the narrow declaration interface between `i386-options.cc` and the rest of the x86 backend.
- Enables offload code, vector-library lowering, function multiversioning, and target attribute validation to share one option implementation.
- Exposes global option/tuning state to code-generation files that need derived decisions without re-parsing command-line options.

## Risks
- Because this header exports mutable global state, include-side users can become tightly coupled to backend option internals.
- Duplicate declarations or enum drift against `i386-options.cc` would fail at compile time, but semantic drift, such as consumers depending on specific side effects of `ix86_option_override()`, is harder to detect.
- The header assumes many GCC internals are already declared; include-order mistakes can produce opaque build failures.

## Test/build signals
- Main build signal is successful compilation and linkage of every x86 backend user of these declarations.
- Any signature mismatch against `i386-options.cc` is caught by the compiler immediately.
- Runtime tests that cover target attributes, SIMD clones, veclib selection, and function-specific option restoration indirectly validate the exported interface declared here.
