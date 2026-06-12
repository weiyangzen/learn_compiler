# Research: sources/gcc/gcc/config/i386/i386-builtins.cc

## Purpose

This file is the x86 backend's builtin implementation hub. It constructs target-specific builtin types and declarations, registers MMX/SSE/AVX/AVX512 and transactional-memory builtins, exposes vectorizer lookup hooks, supports function multiversion dispatch metadata, and folds `__builtin_cpu_is` / `__builtin_cpu_supports` into direct data accesses against libgcc-provided CPU feature variables.

## Important APIs and Data Structures

- `ix86_builtin_type_tab` and `ix86_builtin_func_type_tab`: lazily populated caches for scalar/vector/pointer builtin types and function signatures.
- `ix86_builtins`: indexed table of builtin `tree` declarations keyed by `enum ix86_builtins`.
- `ix86_builtins_isa`: per-builtin metadata recording ISA masks, deferred construction state, function type code, and const/pure flags.
- `struct builtin_description`: declarative record used by generated `bdesc_*` tables for bulk builtin registration.
- `def_builtin`, `def_builtin_const`, `def_builtin_pure`: core helpers that decide whether to materialize a builtin immediately or defer it until a matching function-specific target context appears.
- `ix86_add_new_builtins`: late materialization path for deferred builtins when pragma/attribute-controlled ISA changes make them visible.
- `ix86_init_builtins`: top-level initialization entry that installs builtin types, CPU query builtins, float128 helpers, TM builtins, SIMD builtins, and LP64 dual-ABI varargs helpers.
- `ix86_builtin_vectorized_function`, `ix86_vectorize_builtin_gather`, `ix86_builtin_reciprocal`: vectorizer-facing hooks that map generic operations to x86 builtins when hardware support and shape constraints line up.
- `get_builtin_code_for_version`: parses `target` attributes on multiversioned functions and returns dispatch priority plus optional runtime predicate chain.
- `fold_builtin_cpu`: rewrites CPU query builtins into loads/tests against `__cpu_model` and `__cpu_features2`.

## Control Flow

Initialization starts in `ix86_init_builtins`. It first calls `ix86_init_builtin_types`, which registers `__float80`, `__float128`, `_Float16`, `__bf16`, and all primitive/vector/pointer types generated from `i386-builtin-types.inc`. It then registers CPU identification builtins, direct float128 constants/helpers, TM builtins when TM support exists, the large MMX/SSE-family builtin catalog, and LP64-only `ms_abi`/`sysv_abi` varargs builtins.

Builtin registration is split between immediate and deferred paths. `def_builtin*` records ISA requirements and either emits a `BUILT_IN_MD` declaration immediately or stores enough metadata for later emission. Deferral happens when the current compilation ISA does not expose the builtin but the language frontend can tolerate later `add_builtin_function_ext_scope` publication. `ix86_add_new_builtins` is then called when a new target option scope is entered and emits only the newly reachable declarations.

Vectorization queries enter through `ix86_builtin_vectorized_function` and `ix86_vectorize_builtin_gather`. The former handles a narrow set of scalar-to-vector rounding conversions, guarded by trapping-math and SSE4.1 availability, and falls back to `ix86_veclib_handler` if a veclib integration is installed. The latter validates vector shape, index mode, pointer-width semantics, scale, and AVX2/AVX512 gather support before selecting one of many gather builtin codes.

Function multiversion support enters through `get_builtin_code_for_version`. It parses `target` attributes, optionally re-validates `arch=` strings through `ix86_valid_target_attribute_tree`, computes a priority used by dispatcher ordering, and builds a list of CPU predicates based on `__builtin_cpu_is` / `__builtin_cpu_supports`.

Constant folding for CPU builtins enters through `fold_builtin_cpu`. It lazily creates canonical external declarations for `__cpu_model` and `__cpu_features2`, validates the string argument, then emits tree expressions comparing CPU model/subtype fields or masking feature bitsets.

## Dependencies

- Generated metadata from `i386-builtin-types.inc` and `i386-builtin.def` supplies type enumerations, function signatures, and the `bdesc_*` tables consumed here.
- GCC middle-end and frontend tree-building APIs such as `build_function_type`, `add_builtin_function`, `build_string_literal`, `build_decl`, `lookup_attribute`, and `lang_hooks.types.register_builtin_type`.
- x86 target option globals and predicates such as `ix86_isa_flags`, `ix86_isa_flags2`, `TARGET_AVX2`, `TARGET_AVX512VL`, `TARGET_LP64`, `TARGET_MMX_WITH_SSE`, and `flag_tm`.
- Function attribute/target machinery including `DECL_FUNCTION_SPECIFIC_TARGET`, `target_option_default_node`, `current_target_pragma`, and `ix86_valid_target_attribute_tree`.
- libgcc CPU-detection ABI from `libgcc/config/i386/cpuinfo.c`, specifically `__cpu_model` and `__cpu_features2`.

## Integration Points

- Language frontends consume `ix86_builtin_decl`, `get_ix86_builtin`, and deferred registration behavior to make target builtins visible at the right scope.
- The vectorizer asks `ix86_builtin_vectorized_function`, `ix86_vectorize_builtin_gather`, and `ix86_builtin_reciprocal` for architecture-specific lowering opportunities.
- GCC function multiversioning uses `get_builtin_code_for_version` to synthesize runtime dispatch checks from `target` attributes.
- CPU feature builtins integrate with libgcc's runtime CPU probing ABI through `fold_builtin_cpu`.
- Transactional memory support reuses generic TM builtin declarations to mirror their attributes on vector TM x86 variants.

## Risks

- Deferred builtin publication depends on exact ISA mask bookkeeping in `deferred_isa_values` / `deferred_isa_values2`; mistakes can hide valid builtins or register them too early.
- The file hardcodes many builtin tables and special cases, so enum ordering or generated-table drift can silently misindex declarations despite the local `BDESC_VERIFY` assertions.
- CPU multiversion parsing mixes string tokenization, arch alias tables, and feature priority heuristics; unsupported or newly added features can fail dispatch generation with user-facing errors.
- `fold_builtin_cpu` assumes string-literal arguments and exact synchronization with libgcc's struct/bitset layout. Any ABI divergence would miscompile folded predicates.
- Vectorizer hooks encode many mode-specific cases. Missing a new vector mode or ISA flavor can degrade optimization without producing obvious failures.

## Test/Build Signals

- `BDESC_VERIFY` / `BDESC_VERIFYS` checks provide compile-time consistency signals that generated builtin tables still match enum layout.
- Successful backend builds require this file to stay synchronized with `i386-builtin.def`, `i386-builtin-types.inc`, target option definitions, and libgcc CPU feature metadata.
- Runtime-facing confidence comes from GCC tests that exercise x86 intrinsics visibility, `target` multiversion dispatch, `__builtin_cpu_*` folding, vectorizer gather lowering, and TM intrinsic availability.
