# Research: sources/gcc/gcc/builtins.h

## Purpose
`builtins.h` is the public interface for GCC's builtin expansion and folding subsystem. It exposes target-specific builtin state, string-length analysis structures, and the callable entry points used by front ends, folders, and RTL expansion code.

## Important APIs/data structures
- `struct target_builtins` stores per-target calling/return register copy modes for `__builtin_apply*`-style support:
  - `x_apply_args_mode[FIRST_PSEUDO_REGISTER]`
  - `x_apply_result_mode[FIRST_PSEUDO_REGISTER]`
  - `x_apply_args_size_plus_one`
  - `x_apply_result_size_plus_one`
- Global target state is exposed through `default_target_builtins` and `this_target_builtins`, with `SWITCHABLE_TARGET` selecting pointer indirection vs a fixed singleton.
- `struct c_strlen_data` captures a three-point string-length range model:
  - `minlen`, `maxbound`, `maxlen`
  - `decl` for known unterminated arrays
  - `off` for non-constant offsets
- Main callable APIs include:
  - classification/query helpers: `called_as_built_in`, `builtin_mathfn_code`, `builtin_with_linkage_p`, `type_to_class`, `is_simple_builtin`, `is_inexpensive_builtin`, `readonly_data_expr`
  - alignment and string analysis: `get_object_alignment_*`, `get_pointer_alignment_*`, `c_strlen`, `string_length`, `get_memory_rtx`
  - expansion hooks: `expand_builtin`, `default_expand_builtin`, `expand_builtin_memset`, `expand_builtin_saveregs`, `expand_builtin_trap`, `expand_builtin_setjmp_*`, `maybe_emit_call_builtin___clear_cache`
  - folding hooks: `fold_builtin_expect`, `fold_builtin_constant_p`, `fold_call_expr`, `fold_call_stmt`, `fold_builtin_call_array`, `avoid_folding_inline_builtin`, `fold_builtin_next_arg`
  - internal-function bridging: `associated_internal_fn(...)`, `replacement_internal_fn`, `expand_ifn_atomic_*`, `expand_builtin_crc_table_based`
  - varargs support: `std_build_builtin_va_list`, `std_fn_abi_va_list`, `std_canonical_va_list_type`, `std_expand_builtin_va_start`

## Control flow
- This header itself has no runtime control flow; it defines the contracts other builtin implementation units must satisfy.
- The intended pipeline implied by the declarations is:
  - front ends identify or create builtin calls,
  - folding helpers attempt tree-level simplification,
  - replacement/association helpers map calls to `internal_fn` forms where profitable,
  - expansion helpers lower remaining builtins to RTL or fallback calls,
  - target-specific state in `target_builtins` guides low-level `apply`/return-value handling.
- `c_strlen_data` shows that string-related optimization and diagnostics share a common analysis object rather than ad hoc scalar returns.

## Dependencies
- Includes `<mpc.h>`, signaling direct coupling to complex arithmetic folding helpers such as `do_mpc_arg2`.
- Uses core GCC types that must already be visible to includers: `tree`, `rtx`, `gcall`, `combined_fn`, `internal_fn`, `machine_mode`, `fixed_size_mode`, `scalar_mode`, `location_t`, and `HOST_WIDE_INT`.
- Depends on target configuration macros like `FIRST_PSEUDO_REGISTER` and `SWITCHABLE_TARGET`.

## Integration points
- Front ends and middle-end folders include this header to invoke builtin recognition, folding, and expansion services.
- Backend-specific code contributes to the target-global `target_builtins` state and consumes `this_target_builtins`.
- String and alignment diagnostics/optimizations integrate through `c_strlen`, `get_object_alignment*`, and `get_pointer_alignment*`.
- Internal function infrastructure is tied in through `associated_internal_fn` and `replacement_internal_fn`, connecting source-level builtins to optimizer-friendly internal operations.

## Risks
- Many declarations operate on GCC internal IR types without encapsulation. Signature drift between this header and implementations can break broad swaths of the compiler.
- `target_builtins` embeds arrays sized by `FIRST_PSEUDO_REGISTER`; target configuration errors can corrupt builtin apply/return support in subtle ways.
- `c_strlen_data` separates optimistic (`maxbound`) and conservative (`maxlen`) bounds. Mixing them up would risk either missed diagnostics or unsound optimization.
- The header exposes both tree folding and RTL expansion entry points; callers need to invoke them in the correct compilation phase or they can observe malformed IR.

## Test/build signals
- Successful compiler builds across targets are the first signal because many TUs include this header and depend on exact type visibility.
- Regressions would typically surface in builtin folding tests, varargs lowering, string/bounds diagnostics, atomic/internal-fn expansion, or target-specific `__builtin_apply*` behavior.
- The presence of both generic and target-sensitive APIs suggests that good coverage requires language-front-end tests plus backend execution or assembly-scan tests.
