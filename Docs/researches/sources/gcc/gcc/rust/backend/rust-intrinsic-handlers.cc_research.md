# Research: sources/gcc/gcc/rust/backend/rust-intrinsic-handlers.cc

## Purpose
This file implements GCC Rust backend lowering for a large set of language intrinsics. Its job is to synthesize GCC `tree` function bodies for intrinsic `TyTy::FnType` signatures, cache/reuse previously emitted declarations, and bridge Rust semantics onto GCC builtins or explicit tree expressions. The file is the main execution path for backend intrinsic expansion rather than a registration table only.

## Important APIs/data structures
- `Context`: supplies mangling (`mangle_item`), declaration lookup (`lookup_function_decl`), block/function stacks, statement emission, and type context access.
- `TyTy::FnType`, `TyTy::BaseType`, `TyTy::ADTType`, `TyTy::PlaceholderType`: drive intrinsic signature checks, substitution resolution, and enum metadata queries.
- `Backend::*` helpers: `function`, `block`, `function_set_parameters`, `return_statement`, `call_expression`, `constructor_expression`, `temporary_variable`, `assignment_statement`, `exception_handler_statement`, and `var_expression` are the main codegen building blocks.
- Helper routines:
  - `check_for_cached_intrinsic` avoids duplicate emission by mangled name plus type identity.
  - `compile_intrinsic_function` constructs the `FUNCTION_DECL` and marks it artificial/inline/constexpr-friendly.
  - `compile_fn_params`, `enter_intrinsic_block`, `finalize_intrinsic_block` form the common prologue/epilogue for emitted intrinsic bodies.
  - `build_atomic_builtin_name` maps integer monomorphizations to GCC atomic builtin suffixes.
- `HandlerBuilder` lambdas wrap parameterized handlers such as `wrapping_op`, `atomic_store/load`, `copy`, `expect`, `try_handler`, and `unchecked_op`.

## Control flow
Most handlers follow a uniform pattern:
1. Assert the Rust signature shape and substitution count.
2. Reuse a cached declaration if `Context::lookup_function_decl` finds one.
3. Emit a new `FUNCTION_DECL` with `compile_intrinsic_function`.
4. Compile parameters and attach them with `Backend::function_set_parameters`.
5. Open a backend block, build GCC tree statements, emit a return if needed, then finalize the function body.

The file then specializes this pattern per intrinsic family:
- Arithmetic intrinsics:
  - `wrapping_op` emits direct `PLUS_EXPR`/`MINUS_EXPR`/`MULT_EXPR`.
  - `op_with_overflow` calls `__builtin_{add,sub,mul}_overflow`, stores the boolean overflow flag, and returns a tuple `(value, overflowed)`.
  - `unchecked_op` emits a raw arithmetic tree after only basic integer validation.
- Memory and pointer intrinsics:
  - `copy` lowers to `__builtin_memcpy` or `__builtin_memmove` with `count * size_of::<T>()`.
  - `move_val_init` uses `__builtin_memcpy` from the source object into destination storage.
  - `offset` delegates element-stride pointer arithmetic to `pointer_offset_expression`.
  - `transmute` checks source/target bit sizes and returns a reinterpretation through pointer casting and dereference.
  - `sizeof_handler` and `uninit` synthesize size constants or temporary storage. `uninit` currently fills storage with `0x01` via `__builtin_memset` before returning it.
- Atomic intrinsics:
  - `atomic_store` and `atomic_load` derive a builtin name from the monomorphized integer type and pass the requested memory ordering as an integer constant.
  - Unsupported signed or size-based atomics terminate with `rust_sorry_at`.
- Bit operations:
  - `bswap_handler` selects width-specific byte-swap builtins, with a 128-bit fallback implemented by two 64-bit swaps and manual stores.
  - Shared `ctlz_handler`/`cttz_handler` select the narrowest matching builtin, insert zero guards for the safe variants, and omit them for `_nonzero` forms where zero is Rust UB.
  - `rotate`, `rotate_left`, `rotate_right` emit `LROTATE_EXPR`/`RROTATE_EXPR`.
- Control-flow/optimization intrinsics:
  - `expect` lowers to `__builtin_expect` and casts through `long` and back to `bool`.
  - `assume` emits `IFN_ASSUME`.
  - `try_handler` creates a try/catch tree shape around user-provided callbacks unless panic strategy is abort, in which case it emits only the normal path.
- Type/enum metadata:
  - `discriminant_value` resolves the enum representation type and reads field 0 from the dereferenced enum object when the substituted type is an enum.
  - `variant_count` computes a compile-time constant from `ADTType::number_of_variants`.
- Stub path:
  - `sorry` reports unimplemented intrinsics and returns `error_mark_node`.

## Dependencies
- Rust frontend/backend glue: `rust-compile-context.h`, `rust-compile-type.h`, `rust-compile-fnparam.h`, `rust-builtins.h`, `rust-diagnostics.h`, `rust-location.h`, `rust-session-manager.h`, `rust-tree.h`, `rust-gcc.h`.
- GCC tree/builtin support: `tree-core.h`, `fold-const.h`, builtin declarations such as `builtin_decl_explicit`, tree constructors like `build2`, `fold_build*`, `build_call_expr_loc`, `build_fold_addr_expr_loc`, and type nodes like `integer_type_node`, `uint32_type_node`.
- Constant-expression support: `maybe_save_constexpr_fundef`.

## Integration points
- Called from the Rust backend’s intrinsic dispatch layer through exported `handlers::*` functions and `HandlerBuilder` factories.
- Relies on `Context` symbol mangling and declaration caches so intrinsic definitions share the same naming and monomorphization model as normal functions.
- Uses `BuiltinsContext` as the bridge between Rust intrinsic names and GCC builtin declarations.
- Depends on `rust-tree.cc` utilities such as `pointer_offset_expression` for pointer math semantics shared with the broader backend.
- `finalize_intrinsic_block` marks emitted functions constexpr-capable and pushes them into the context’s function list, so later pipeline stages can gimplify and optimize them like normal GCC functions.

## Risks
- Multiple intrinsics are explicitly incomplete:
  - atomics reject `usize`, `isize`, and all signed integer types;
  - `ctlz`/`cttz` do not support integers wider than `unsigned long long`;
  - `try_handler` notes missing runtime personality support;
  - prefetch ignores the user locality argument and hardcodes `3`.
- `transmute` diagnoses mismatched sizes but still proceeds to emit the reinterpret cast body, which may leave downstream behavior dependent on error handling conventions.
- `uninit` intentionally fills storage with `0x01` rather than leaving it untouched, reflecting a workaround rather than faithful uninitialized semantics.
- `atomic_load` explicitly disables readonly treatment with an in-file comment questioning purity semantics.
- The file assumes many invariants with `rust_assert`, so unsupported type shapes or bad substitutions can hard-fail compilation instead of reporting structured user diagnostics.

## Test/build signals
- This file is rich in direct diagnostic hooks: `rust_error_at`, `rust_sorry_at`, `rust_inform`, and `rust_assert` indicate the expected failure surfaces.
- Comments document semantic edge cases that should be validated by tests:
  - zero handling for `ctlz`/`cttz`;
  - sign-extension avoidance when widening signed integers;
  - 128-bit `bswap` fallback behavior;
  - panic-abort bypass in `try_handler`;
  - enum discriminant extraction and variant counting.
- Build integration is sensitive to GCC builtin availability. Missing builtins generally become `rust_assert` failures or `error_mark_node`, so target coverage matters.
