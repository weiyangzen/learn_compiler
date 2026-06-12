# Research: sources/gcc/gcc/builtins.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f1208e9b47d4_0001: lines 1-8197
- chunk_acc5a7600d0c_0002: lines 8198-12792

## Synthesized Findings

### chunk_f1208e9b47d4_0001 lines 1-8197

# Chunk Research: chunk_f1208e9b47d4_0001

Source: `sources/gcc/gcc/builtins.cc`  
Line range: 1-8197

## Scope Summary

This chunk covers the start of GCC's builtin expansion implementation. It defines global builtin metadata, target-sensitive helper state, constant-string and alignment queries, low-level RTL expansion for nonlocal control flow, `__builtin_apply`/`__builtin_return`, math builtin selection and expansion, memory/string builtin expansion, varargs and frame/stack helpers, stack scrubbing helpers, trampoline and descriptor helpers, legacy `__sync` and newer `__atomic` expansion helpers, inline byte comparison support, speculation-safe values, CRC builtins, and the first part of the central `expand_builtin` dispatcher.

The file-level warning at the top says this file is legacy for builtin simplifications: new simplifications should generally live in `match.pd` or `gimple-fold.cc`, while this file still owns RTL expansion and some constant folding/diagnostic support.

## APIs And Entry Points

Public or cross-file visible APIs in this chunk include:

- Builtin metadata/state: `built_in_class_names`, `built_in_names`, `builtin_info`, `force_folding_builtin_constant_p`, target printf character globals such as `target_newline`, `target_percent`, `target_percent_c`, `target_percent_s`, and `target_percent_s_newline`.
- Builtin naming and dispatch support: `called_as_built_in`, `mathfn_built_in`, `mathfn_built_in_explicit`, `mathfn_built_in_type`, `associated_internal_fn` overloads, `replacement_internal_fn`, and `expand_builtin`.
- Alignment and string helpers: `get_object_alignment_2`, `get_object_alignment_1`, `get_object_alignment`, `get_pointer_alignment_1`, `get_pointer_alignment`, `string_length`, `c_strlen`, `c_readstr`, and `get_memory_rtx`.
- Nonlocal control flow and setjmp support: `expand_builtin_setjmp_setup`, `expand_builtin_setjmp_receiver`, `expand_builtin_update_setjmp_buf`, and internal helpers for return addresses, longjmp, and nonlocal goto.
- Untyped calls/returns: `expand_builtin_apply_args`, `expand_builtin_apply`, `expand_builtin_return`, and `expand_builtin_saveregs`.
- Varargs/frame/stack helpers: `expand_builtin_next_arg`, `stabilize_va_list_loc`, `std_build_builtin_va_list`, `std_fn_abi_va_list`, `std_canonical_va_list_type`, `expand_builtin_va_start`, `expand_builtin_va_end`, `expand_builtin_va_copy`, `expand_builtin_frame_address`, `expand_builtin_stack_address`, `expand_stack_save`, and `expand_stack_restore`.
- Memory/string expansion entry points: `expand_builtin_memset`, `builtin_memset_read_str`, `builtin_strncpy_read_str`, `expand_builtin_crc_table_based`, plus many static expanders for `memcpy`, `memmove`, `mempcpy`, `strcpy`, `stpcpy`, `strncpy`, `strlen`, `strnlen`, `memcmp`, `strcmp`, and `strncmp`.
- Trap/cache/trampoline support: `expand_builtin_trap`, `default_emit_call_builtin___clear_cache`, `maybe_emit_call_builtin___clear_cache`, `expand_builtin___clear_cache`, `expand_builtin_init_trampoline`, `expand_builtin_adjust_trampoline`, `expand_builtin_init_descriptor`, and `expand_builtin_adjust_descriptor`.
- Atomic expansion entry points: `expand_ifn_atomic_compare_exchange`, `expand_ifn_atomic_bit_test_and`, `expand_ifn_atomic_op_fetch_cmp_0`, and static helpers for `__sync_*`, `__atomic_*`, lock-free queries, and fences.

Many declared fold helpers, checked-memory helpers, MPFR helpers, and later dispatcher cases are only declared in this chunk and are defined after line 8197.

## Control Flow

The dominant control-flow pattern is "try inline RTL expansion, otherwise return `NULL_RTX` or fall back to `expand_call`." Individual expanders first validate the argument list with `validate_arglist`, expand operands with `expand_expr`/`expand_normal`, consult target hooks or optabs, emit RTL when possible, and otherwise let the normal library call path handle the call.

The central dispatcher `expand_builtin` begins at line 7841 and is incomplete in this chunk. Before its switch, it delegates machine-dependent builtins to `targetm.expand_builtin`, routes selected memory builtins through ASan/HWASan interceptors, chooses library calls at `-O0` for most non-internal builtin names, maps ignored results to `const0_rtx`, and drops ignored pure/const calls after evaluating only side-effecting arguments. The switch cases visible here cover floating-point math (`fabs`, `copysign`, `fma`, classification, rounding, `powi`, `cexpi`, `sin`, `cos`, `sincos`, fenv), `__builtin_apply*`, varargs-pack diagnostics, `next_arg`, clear-cache, classify/constant/frame/return/stack address, `strub`, aggregate incoming address, alloca, ASan alloca unpoisoning, stack save/restore, bswap, bitreverse, and then ends mid-case at `CASE_INT_FN (BUILT_IN_FFS)`.

Alignment flow starts with object references. `get_object_alignment_2` strips to the inner reference, combines declaration/type/constant alignment with pointer alignment, explicit `BIT_AND_EXPR` masks, `TARGET_MEM_REF` index effects, variable offset trailing-zero facts, and polynomial bit-position constraints. `get_pointer_alignment_1` recurses through `ADDR_EXPR` and `POINTER_PLUS_EXPR`, uses SSA pointer info where available, and returns conservative byte alignment otherwise.

String length flow is conservative. `c_strlen` strips conditionals/compound expressions when safe, resolves a `string_constant`, respects element size, handles unknown offsets only for byte strings, records unterminated-string metadata in `c_strlen_data`, warns on provably out-of-bounds constant-string offsets, and returns `NULL_TREE` when runtime evaluation is required.

Setjmp/longjmp/nonlocal-goto flow emits explicit frame pointer, receiver label, and stack-save state into a setjmp buffer using a private alias set. Longjmp and nonlocal-goto either use target patterns or manually restore stack/frame state, emit blockage/clobbers/uses, indirect-jump to the target label, and mark the jump as `REG_NON_LOCAL_GOTO`.

`__builtin_apply` flow caches target-specific argument/result block sizes in `this_target_builtins`, saves incoming argument registers at function entry, builds a temporary outgoing argument block, restores saved registers for an untyped call, records call usage, saves return registers into a result block, then restores the original stack. `__builtin_return` reverses that by restoring return registers or using a target untyped-return pattern.

Math expansion flow maps combined functions and builtin function codes to type-specific builtins and internal functions, checks optabs/target support, stabilizes side-effecting operands with `builtin_save_expr`, emits optab instructions for FMA, sin/cos/sincos, interclass math, fenv operations, `cexpi`, `issignaling`, integer rounding, `powi`, `fabs`, `copysign`, and `signbit`, and falls back to calls when errno, target support, or mode constraints prevent inline expansion.

Memory/string flow uses `get_memory_rtx` to build all-aliasing `BLKmode` MEMs with correct address-space and MEM attributes. Copy-family expansion uses `emit_block_move_hints`, constant-byte representations via `getbyterep`, `store_by_pieces`, and return-mode handling for begin/end/end-minus-one return values. Set-family expansion uses `set_storage_via_setmem`, `clear_storage_hints`, `store_by_pieces`, and `try_store_by_multiple_pieces` for variable-size memset lowering. Compare-family expansion tries inline byte comparisons for short constant string/object cases, target compare-string patterns, and by-pieces comparison before falling back.

Atomic flow normalizes object modes, constructs volatile memory-barrier MEMs with `ALIAS_SET_MEMORY_BARRIER`, validates or promotes memory models, tries inline atomic optabs when `flag_inline_atomics` is true, and otherwise rewrites selected calls to alternate library builtins. Compare-exchange carefully avoids racing stores to the expected pointer by using a fresh pseudo for old values and conditionally writing back only on failure.

## State And Data Dependencies

This chunk mutates or depends on broad compiler backend state:

- Target state: `targetm` hooks and optabs control almost every expansion decision, including prefetch, trampoline, clear-cache, math, atomics, OpenACC dimensions, thread pointer, and builtin machine-dependent expansion.
- Function RTL state: `cfun`, `crtl`, `current_function_decl`, `apply_args_value`, `parm_birth_insn`, `trampolines_created`, stack pointer/frame pointer RTLs, call frame notes, and emitted RTL sequences are directly modified.
- Global builtin metadata: `builtin_info`, `built_in_names`, `built_in_class_names`, and `this_target_builtins` back declarations, lookup, and cached target-specific apply sizes/modes.
- Diagnostic and optimization flags: `optimize`, `optimize_size`, `flag_inline_atomics`, `flag_inline_stringops`, `flag_unsafe_math_optimizations`, `flag_errno_math`, `warn_sync_nand`, `warn_stringop_overflow`, sanitizer flags, coverage instrumentation, and OpenACC function attributes alter expansion or warnings.
- Alias and memory state: string/memory expanders intentionally use alias set 0 for stringops, setjmp uses a dedicated lazily allocated alias set, atomics use `ALIAS_SET_MEMORY_BARRIER` and volatile MEMs, and stack scrubbing uses direct stack stores for security-sensitive ordering.
- Tree/GIMPLE state: several helpers inspect `CALL_EXPR` arguments, mutate stabilized arguments in place, rewrite call function operands temporarily, build new call trees, query SSA pointer info, and consume GIMPLE call LHS/internal function codes for internal atomic expansion.

## Dependencies

Major included subsystems are RTL construction/emission (`rtl.h`, `emit-rtl.h`, `expr.h`, `explow.h`, `expmed.h`, `optabs.h`, `recog.h`), tree and GIMPLE APIs (`tree.h`, `gimple.h`, `gimple-fold.h`, `tree-vrp.h`, `tree-ssanames.h`, `tree-dfa.h`, `gimple-range.h`, `pointer-query.h`), call and varargs infrastructure (`calls.h`, `stmt.h`, `function` state through backend headers), diagnostics (`diagnostic-core.h`, `intl.h`, access warnings), sanitizer integration (`asan.h`), MPFR/constant folding (`realmpfr.h`, `fold-const*`), OpenACC/OpenMP constants, strub support, file-prefix remapping, and target/libfunc hooks.

External helpers heavily used but not defined in this chunk include `string_constant`, `getbyterep`, `emit_block_move_hints`, `clear_storage_hints`, `set_storage_via_setmem`, `expand_atomic_*`, `expand_sync_lock_test_and_set`, `can_compare_and_swap_p`, `can_atomic_load_p`, `targetm.libc_has_function`, `targetm.libc_has_fast_function`, `expand_builtin_next_arg` validation helpers, checked-object-size helpers, and fold helpers declared near the top.

## Risks And Edge Cases

- The file intentionally mixes tree mutation, RTL emission, diagnostics, and fallback call construction. A failed inline path must restore or avoid committing partial RTL; several helpers use `start_sequence`/`end_sequence`, `delete_insns_since`, or stabilized arguments to manage this.
- Many expanders depend on `validate_arglist`; wrong type validation can silently fall back to a call or return `const0_rtx`, changing diagnostics or codegen.
- Alignment helpers are conservative but subtle around explicit pointer masks, polynomial offsets, target memory references, function addresses with encoded bits, and SSA pointer-info approximations.
- String helpers must avoid evaluating side effects when only folding a value; `c_strlen` distinguishes `only_value` modes and uses `SAVE_EXPR` for unknown offsets.
- `__builtin_apply` and nonlocal control-flow helpers are highly target-sensitive and interact with frame pointer elimination, stack realignment, static chains, call-used registers, and nonlocal-goto notes.
- Memory/string inline expansion must preserve exact return pointer semantics for `mempcpy`/`stpcpy`, avoid duplicate diagnostics, handle overlapping `memmove`, and avoid unsafe transformation when object-size analysis indicates overflow.
- `try_store_by_multiple_pieces` has complex range and overflow logic for variable-length memset. Off-by-one errors here could emit too many stores, miss stores, or create inefficient dynamic tests.
- Atomics deliberately discard normal alias information and enforce volatile memory-barrier MEMs. Relaxing that would risk violating full-barrier semantics. Memory model validation also promotes invalid or unsupported combinations to `seq_cst`.
- Compare-exchange code contains race-avoidance comments; changing the conditional expected-value writeback could introduce incorrect stores visible to other threads.
- ASan/HWASan and kernel sanitizer hooks intentionally bypass normal builtin expansion for selected intercepted memory functions. Expanding them inline anyway could miss sanitizer checks.
- `expand_builtin` is split by the chunk boundary, so dispatcher behavior cannot be fully understood from this report alone.

## Unresolved Cross-Chunk References

- `expand_builtin` continues after line 8197. The visible chunk ends immediately after `CASE_INT_FN (BUILT_IN_FFS):`, so all subsequent integer, memory, string, checked, atomic, object-size, OpenACC, speculation, CRC, and fallback dispatcher cases must be reconciled with later chunks.
- Fold helpers declared in lines 159-186 and many warning/checking helpers are defined after this chunk, including object-size and `_chk` builtin handling.
- `validate_arg`, `rewrite_call_expr`, `fold_builtin_next_arg`, `expand_builtin_next_arg`, and several varargs/folding helpers are only partially visible or forward-referenced in this chunk.
- MPFR helpers `do_mpfr_remquo` and `do_mpfr_lgamma_r` are declared but not defined here.
- `expand_builtin_object_size`, `expand_builtin_memory_chk`, `maybe_emit_chk_warning`, `maybe_emit_sprintf_chk_warning`, and `fold_builtin_object_size` are declared but not implemented in this line range.
- `target_newline`, `target_percent`, `target_c`, and `target_s` are declared here; their initialization and use may be in later code.
- The final per-file view must merge this chunk with later chunks because this chunk covers setup and the first half of the dispatcher, while later chunks likely cover folding/diagnostics and completion of builtin expansion.


### chunk_acc5a7600d0c_0002 lines 8198-12792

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

