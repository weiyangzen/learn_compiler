# Chunk Research: chunk_acc5a7600d0c_0002

Source path: `sources/gcc/gcc/builtins.cc`
Line range: 8198-12792

## Scope

This chunk starts in the middle of the normal builtin RTL expansion switch and runs through a large part of tree/GIMPLE builtin folding support. It then covers checked-memory/object-size expansion helpers, target-character initialization, MPFR/MPC constant-folding helpers, builtin cost/linkage predicates, `access_ref::offset_bounded`, and the builtin function-specification table.

The chunk does not include the beginning of `expand_builtin`, many expander helper definitions, or later code after `builtin_fnspec`.

## APIs And Entry Points

- The visible tail of `expand_builtin` handles integer bit-query builtins (`ffs`, `clz`, `ctz`, `clrsb`, `popcount`, `parity`), string/memory builtins, setjmp/longjmp/nonlocal goto helpers, traps/unreachable, DWARF/EH/varargs helpers, trampoline/descriptor helpers, fork/exec, legacy `__sync_*`, C11/GNU `__atomic_*`, object-size and fortified `_chk` builtins, thread-pointer builtins, OpenACC parlevel builtins, speculation-safe values, and CRC/reversed-CRC builtins before falling back to `expand_call` for normal library calls.
- `builtin_mathfn_code` recognizes a tree call to a normal builtin and validates argument count/type classes against the callee prototype before returning `DECL_FUNCTION_CODE`.
- Folding dispatch is split by arity: `fold_builtin_0`, `fold_builtin_1`, `fold_builtin_2`, `fold_builtin_3`, and `fold_builtin_varargs`, all reached through `fold_builtin_n`.
- Public folding wrappers are `fold_call_expr`, `fold_builtin_call_array`, and `fold_call_stmt`; they screen out unfinished varargs packs, defer selected always-inline builtins, delegate machine-dependent builtins to `targetm.fold_builtin`, and otherwise call `fold_builtin_n`.
- Argument validation helpers are `validate_arg` for trees and `validate_gimple_arglist` for GIMPLE calls.
- Other visible exported helpers include `fold_builtin_constant_p`, `fold_builtin_expect`, `fold_builtin_next_arg`, `default_expand_builtin`, `readonly_data_expr`, `init_target_chars`, `do_mpc_arg2`, `set_builtin_user_assembler_name`, `is_simple_builtin`, `is_inexpensive_builtin`, `target_char_cst_p`, `builtin_with_linkage_p`, `access_ref::offset_bounded`, and `builtin_fnspec`.

## Control Flow

Builtin expansion is a large switch on `fcode`. Each case tries a specialized inline expansion and returns an `rtx` on success; failing cases usually `break`, allowing the final `expand_call (exp, target, ignore)` to emit a normal call. Some cases intentionally rewrite the `CALL_EXPR` before falling through: `BUILT_IN_STRCMP_EQ` and `BUILT_IN_STRNCMP_EQ` first try memcmp-style equality expansion and then restore strcmp/strncmp call shape when inline expansion fails; atomic compare-exchange drops the weak parameter when falling back to an external library call.

Setjmp/longjmp expansion validates argument lists, expands buffers and labels, updates `nonlocal_goto_handler_labels`, clears `FORCED_LABEL`, and emits target-specific setup/receiver/longjmp code. Trap, unreachable, prefetch, fences, `va_end`, several EH/DWARF hooks, and thread-pointer setters mostly emit side-effecting code and return `const0_rtx`.

Tree folding follows a staged pattern. `fold_call_expr`, `fold_builtin_call_array`, and `fold_call_stmt` identify builtin callees, reject incomplete `__builtin_va_arg_pack` forms, avoid premature folding for always-inline fortified wrappers, and dispatch by arity. `fold_builtin_n` wraps successful results in a `NOP_EXPR` with the call location, while `fold_call_stmt` unwraps that `NOP_EXPR` when it needs to propagate GIMPLE statement locations to the real replacement expression.

Constant and classification folds use local helpers. Examples include `__builtin_constant_p`, `__builtin_expect`, `strlen`, `inf`/`huge_val`, `sincos`, `memcmp`, ASCII/digit predicates, `fabs`/`abs`, complex argument extraction, `frexp`, `modf`, floating classification predicates, `fpclassify`, unordered comparisons, `iseqsig`, arithmetic overflow builtins, generic bit-query builtins, and add-with-carry/sub-with-borrow builtins.

Checked-memory expansion validates `_chk` argument shapes, calls `check_access`, and either lowers to the unchecked builtin, returns simple pointer results for no-op self copies, rewrites read-only `memmove_chk` sources through `memcpy_chk`, or declines expansion so the caller emits the checking library call.

## State And Invariants

- Folding and expansion use GCC tree and RTL global state: `cfun`, `current_function_decl`, `input_location`, `line_table`, `folding_initializer`, `force_folding_builtin_constant_p`, `sanitize_flags_p`, target hooks, builtin decl tables, optabs, and target character globals.
- `fold_builtin_constant_p` returns definite zero for side-effecting expressions, aggregate/pointer non-literals, initializer folding, missing `cfun`, or forced folding; otherwise it can defer by returning `NULL_TREE`.
- `fold_builtin_expect` avoids nesting `builtin_expect` around an existing expect call, distributes expectations over short-circuit `&&`/`||`, and avoids folding weak-symbol addresses to constants.
- `frexp`, `modf`, `remquo`, `lgamma_r`, overflow, and addc/subc folds build `COMPOUND_EXPR` results with explicit stores and mark store expressions as side-effecting.
- Bit-query folding preserves zero-argument semantics carefully: optional fallback values for `clzg`/`ctzg` are kept only when they match target-defined zero behavior or when `_BitInt` lowering is expected to handle them.
- `init_target_chars` has a static one-time `init` flag and initializes target-charset encodings for newline, percent, `c`, `s`, and derived format strings.
- `builtin_fnspec` returns compact `attr_fnspec` strings describing memory reads, writes, allocation, free/barrier behavior, and argument relationships for alias analysis.

## Dependencies

This chunk depends on many helpers and subsystems outside the range:

- Expansion helpers defined earlier or elsewhere: string/memory expanders, setjmp/EH/DWARF expanders, varargs expanders, trampoline/descriptor expanders, sync/atomic expanders, speculation-safe expansion, CRC table expansion, thread-pointer and OpenACC expansion.
- Folding/checking helpers: `fold_const_call`, `fold_builtin_atomic_*`, `check_access`, `check_strncat_sizes`, `check_nul_terminated_array`, `warn_string_no_nul`, `c_strlen`, `c_getstr`, `compute_builtin_object_size`, and `arith_overflowed_p`.
- Target and mode infrastructure: `targetm`, `interclass_mathfn_icode`, `direct_internal_fn_supported_p`, `CLZ_DEFINED_VALUE_AT_ZERO`, `CTZ_DEFINED_VALUE_AT_ZERO`, `REAL_MODE_FORMAT`, `MODE_COMPOSITE_P`, `DECIMAL_FLOAT_MODE_P`, optabs, machine modes, and builtin/internal function enums.
- GCC tree/RTL constructors and predicates: `build_call_expr*`, `fold_build*`, `omit_*_operand_loc`, `builtin_save_expr`, `save_expr`, `build_fold_indirect_ref`, `expand_expr`, `expand_call`, `label_rtx`, and many type predicates.
- MPFR/MPC support for constant folding: `mpfr_*`, `mpc_*`, `auto_mpfr`, `real_from_mpfr`, `mpfr_from_real`, and target rounding metadata.
- Alias-analysis users of `builtin_fnspec`, especially the referenced `tree-ssa-structalias.cc:find_func_aliases`, are outside this chunk.

## Risks

- The expansion switch has many deliberate fallbacks to library calls. Any change that returns `const0_rtx`, rewrites `exp`, or breaks too early can alter whether side effects are emitted inline or by a call.
- Several folds preserve side effects through `omit_*_operand_loc`, `COMPOUND_EXPR`, and explicit `TREE_SIDE_EFFECTS`. Incorrect simplification could drop evaluation of pointer, length, or output-parameter expressions.
- Fortify behavior depends on `avoid_folding_inline_builtin`; folding always-inline wrappers too early can skip `_FORTIFY_SOURCE` checks.
- Floating classification and MPFR/MPC folds are target-format sensitive. They depend on radix-2 formats, target rounding mode metadata, infinity/NaN support, IBM extended precision handling, and exactness rules under `flag_rounding_math`.
- `fold_builtin_bit_query` is subtle for extended precision integers, `_BitInt`, optional zero results, and targets without direct internal function support.
- `expand_builtin_memory_chk` currently checks memory as read/write even for memset-like operations, with a visible FIXME. Warning or access-mode changes here can affect diagnostics.
- `fold_builtin_next_arg` destructively rewrites `va_start`/`next_arg` calls after validation. The nearby comment acknowledges known wrong-code risk when optimizers obscure the last named parameter.
- `builtin_fnspec` is a hand-maintained side-effect model. Missing or wrong entries can mislead alias analysis and reorder memory operations incorrectly.

## Unresolved Cross-Chunk References

- The start of `expand_builtin`, including variable setup and earlier switch cases, is before line 8198.
- Definitions for most `expand_builtin_*`, `expand_builtin_atomic_*`, sync helpers, CRC helpers, warning/checking helpers, and object-size computation are outside this chunk.
- Declarations for several helpers folded here appear near the top of the file, while some definitions are earlier than this chunk; this report only covers definitions visible in lines 8198-12792.
- `fold_builtin_varargs` calls `fold_builtin_fpclassify` and `fold_builtin_addc_subc` defined in this chunk, but other varargs transformations using `rewrite_call_expr` may be outside this range.
- `builtin_fnspec` explicitly references `tree-ssa-structalias.cc:find_func_aliases`; the consumer and full semantic interpretation of the fnspec strings are not visible here.
- The chunk ends exactly at the close of `builtin_fnspec`; any later builtin metadata or access-analysis helpers are outside the requested line range.
