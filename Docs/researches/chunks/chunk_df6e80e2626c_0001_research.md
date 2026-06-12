# Chunk Research: chunk_df6e80e2626c_0001

Source: `sources/gcc/gcc/gimple-fold.cc`  
Line range: 1-8328

## Scope

This chunk contains the first major implementation block of GCC's GIMPLE statement folding support. It covers declaration-reference safety for constant folding, constructor and aggregate reference canonicalization, GIMPLE call/statement replacement helpers, a large set of builtin folders for memory/string/stdio/OpenMP/OpenACC/stdarg/atomic/internal functions, `__builtin_clear_padding` lowering, generic `fold_stmt` dispatch, boolean comparison simplification helpers, and the beginning of field-comparison merge support for if-combine.

The requested range ends at line 8328, inside `fold_truth_andor_for_ifcombine`; the rest of that function and later helpers are outside this chunk.

## APIs and Entry Points

- `canonicalize_constructor_val(tree cval, tree from_decl)` (lines 199-267): normalizes constructor values into `is_gimple_min_invariant`-acceptable forms, handling constant classes, `POINTER_PLUS_EXPR` to `ADDR_EXPR`/`MEM_REF`, address references, COMPOUND_LITERAL_EXPR bases, function cgraph node creation, and integer constants with overflow dropped.
- `get_symbol_constant_value(tree sym)` (lines 272-297): returns a foldable constant initializer for a symbol using `ctor_for_folding`, `canonicalize_constructor_val`, and zero initialization for eligible const gimple-register variables.
- `valid_gimple_rhs_p(tree expr)` (starts line 350): validates that a folded tree can legally appear as a GIMPLE assignment RHS, checking operand simplicity for declarations, constants, comparisons, binary/unary/ternary expressions, `ADDR_EXPR`, `CONSTRUCTOR`, `SSA_NAME`, and `BIT_FIELD_REF`.
- `gsi_replace_with_seq_vops(gimple_stmt_iterator *si_p, gimple_seq stmts)` (starts line 574): exported replacement helper that rewires locations, VDEF/VUSE chains, modified flags, and replaces a statement with a sequence.
- `update_gimple_call(gimple_stmt_iterator *si_p, tree fn, int nargs, ...)` (lines 672-684): exported helper that replaces a call with another call while preserving LHS, VOPs, location, and block.
- `gimplify_and_update_call_from_tree(gimple_stmt_iterator *si_p, tree expr)` (lines 725-791): exported helper for replacing a call with a simplified tree expression or call, gimplifying as needed and preserving VOPs.
- `replace_call_with_value(gimple_stmt_iterator *gsi, tree val)` (starts line 795): replaces a call with an assignment to its LHS or a NOP and releases obsolete virtual definitions.
- `get_range_strlen(tree arg, c_strlen_data *pdata, unsigned eltsize)` (starts line 1866): exported wrapper computing string length ranges and object-size-derived bounds.
- `clear_padding_type_may_have_padding_p(tree type)` and `type_has_padding_at_level_p(tree type)` (around lines 4706 and 4718): public padding queries used by clear-padding folding and likely elsewhere.
- `clear_type_padding_in_mask(tree type, unsigned char *mask)` (starts line 5114): public helper that clears type padding bits in an externally supplied mask.
- `gimple_fold_builtin_sprintf(gimple_stmt_iterator *gsi)` and `gimple_fold_builtin_snprintf(gimple_stmt_iterator *gsi)` (lines 3531 and 3661): non-static builtin folders likely exposed through `gimple-fold.h`.
- `optimize_atomic_compare_exchange_p(gimple *stmt)` (starts line 5630): predicate deciding whether an atomic compare-exchange builtin can be rewritten to an internal function.
- `fold_builtin_atomic_compare_exchange(gimple_stmt_iterator *gsi)` (starts line 5692): performs the compare-exchange rewrite into `IFN_ATOMIC_COMPARE_EXCHANGE` and follow-up result/expected assignments.
- `arith_overflowed_p(enum tree_code code, const_tree type, const_tree arg0, const_tree arg1)` (starts line 5761): exported arithmetic overflow predicate for infinite signed precision operations.
- `mark_lhs_in_seq_for_dce(bitmap dce_worklist, gimple_seq seq)` (starts line 6352): records SSA LHS names from generated statements in a DCE worklist.
- `fold_stmt(...)`, `fold_stmt_inplace(...)`, and valueization callbacks `no_follow_ssa_edges`, `follow_single_use_edges`, `follow_all_ssa_edges` (around lines 7076-7155): primary statement folding APIs.
- `fold_truth_andor_for_ifcombine(...)` (starts line 8257): exported if-combine helper for merging field comparisons; body is incomplete in this chunk.

## Internal Control Flow

The folding pipeline in this chunk is centered on `fold_stmt_1` (starts line 6720). It first canonicalizes memory references and operand order, then invokes pattern-based simplification via `gimple_simplify` and `replace_stmt_with_simplification`, then performs statement-kind-specific folding:

- `GIMPLE_ASSIGN`: normalizes boolean comparisons against 0/1, calls `fold_gimple_assign`, and updates RHS if the result is legal and profitable.
- `GIMPLE_CALL`: dispatches to `gimple_fold_call`.
- `GIMPLE_DEBUG`: folds reference values for debug binds.
- `GIMPLE_RETURN`: valueizes returned SSA names when safe.

`gimple_fold_call` (starts line 5994) has several layers:

- Devirtualizes `OBJ_TYPE_REF` calls where possible, including replacing impossible calls with `__builtin_unreachable`.
- Removes static-chain arguments from indirect calls that became direct calls.
- Skips control-altering calls for nonlocal folding.
- Dispatches normal builtins to `gimple_fold_builtin`, target builtins to `targetm.gimple_fold_builtin`, and internal functions to a local switch.
- Folds selected internal functions: `.ASSUME`, `IFN_BUILTIN_EXPECT`, UBSAN checks, GOACC dimension queries, arithmetic overflow/check functions, carry add/sub functions, and masked/length vector load/store operations.

`gimple_fold_builtin` (starts line 5392) is a large switch over `built_in_function` codes. It delegates to specialized helpers for:

- byte/memory builtins: `bcmp`, `bcopy`, `bzero`, `memset`, `memcpy`, `memmove`, `mempcpy`, and `_chk` variants;
- string builtins: `strlen`, `strcpy`, `strncpy`, `stpcpy`, `strcat`, `strncat`, `strchr`, `strrchr`, `strstr`, string compare functions, and `_chk` variants;
- stdio formatting/output: `sprintf`, `snprintf`, `fprintf`, `printf`, `fputs` and unlocked/check variants;
- OpenMP/OpenACC environment queries;
- `realloc`, `__builtin_clear_padding`, `__builtin_constant_p`, and simple stdarg builtins.

If no specialized builtin folder succeeds, `gimple_fold_builtin` falls back to `fold_call_stmt` and then `gimplify_and_update_call_from_tree`.

String-length analysis flows through `get_range_strlen_tree`, recursive `get_range_strlen`, and `get_maxval_strlen` (roughly lines 1544-2050). The recursion follows SSA definitions through simple assignments, nop conversions, conditionals, and PHIs, using a bitmap to break cycles. The result feeds many string and fortified builtin folds.

The `__builtin_clear_padding` path starts with `clear_padding_struct` (line 4230) and recursively scans type layout in `clear_padding_type`. It builds masks of padding bytes/bits, flushes them into inserted stores or union masks, emits loops for large arrays and VLAs, and replaces/removes the original builtin call after insertion.

Boolean-comparison simplification begins around `canonicalize_bool` (line 7180). `same_bool_comparison_p`, `same_bool_result_p`, `and_*`, and `or_*` helpers reason through SSA definitions, PHIs, comparisons, and boolean AND/OR expressions. The chunk also introduces `maybe_fold_comparisons_from_match_pd`, which constructs stack-local temporary GIMPLE assignments and SSA names to reuse match.pd simplification logic without permanently allocating statements.

The field-comparison merge support near the chunk end decodes comparison operands through conversion/mask/shift/load chains (`decode_field_reference`), builds/reuses bit-field loads, and begins `fold_truth_andor_for_ifcombine`, which aims to merge adjacent field comparisons into fewer loads/masks. The implementation continues beyond line 8328.

## State and Mutation

- SSA/VOP state is actively rewritten. Replacement helpers preserve or rebuild `SSA_NAME_DEF_STMT`, `gimple_vuse`, `gimple_vdef`, and virtual operand chains, and release obsolete SSA names/defs when statements are removed.
- Many folders insert temporary statements before the current iterator and then recursively call `fold_stmt` on newly created calls, especially when replacing string builtins with memory builtins.
- Diagnostics state is mutated by warning emission and suppression: `warning_at`, `warn_string_no_nul`, `copy_warning`, `suppress_warning`, and `warning_suppressed_p` are used to avoid duplicate or unsafe warnings after transformations.
- Global/current-function state is consulted heavily: `cfun`, `current_function_decl`, `symtab`, `flag_devirtualize`, `flag_ltrans`, sanitizer flags, optimization-for-size/speed, `ENABLE_OFFLOADING`, `ACCEL_COMPILER`, and target hooks.
- `maybe_fold_comparisons_from_match_pd` uses file-scope temporaries `fosa_bb` and `fosa_unwind` to support flow-sensitive valueization and restore temporarily cleared flow-sensitive SSA info.
- `clear_padding_struct` maintains rolling byte masks, object offsets, size, alignment, union-mask mode, and insertion iterator state while recursively walking type layout.

## Dependencies

Major dependencies visible in this chunk include:

- GCC tree/GIMPLE infrastructure: `tree`, `gimple`, `gcall`, `gassign`, `gcond`, `gimple_stmt_iterator`, `gimple_seq`, `SSA_NAME`, `MEM_REF`, `TARGET_MEM_REF`, `ADDR_EXPR`, `CONSTRUCTOR`, `OBJ_TYPE_REF`, `BIT_FIELD_REF`.
- Folding and matching APIs: `fold_*`, `fold_call_stmt`, `gimple_simplify`, `gimple_match_op`, `maybe_push_res_to_seq`, `fold_const_aggregate_ref`, `combine_comparisons`, `make_bit_field_ref`.
- SSA and CFG utilities: `make_ssa_name`, `release_ssa_name`, `release_defs`, `unlink_stmt_vdef`, `gsi_insert_*`, `gsi_replace*`, dominator queries, basic blocks and edges.
- Builtin and target layers: `built_in_function`, `builtin_decl_implicit/explicit`, `targetm`, optabs, machine modes, alignment hooks, OpenMP/OpenACC constants, internal functions.
- String/object-size diagnostics: `c_strlen`, `c_getstr`, `getbyterep`, `byte_representation`, `compute_builtin_object_size`, `check_bounds_or_overlap`, `check_nul_terminated_array`, `unterminated_array`, warning helpers from `gimple-ssa-warn-*`.
- Interprocedural/symbol visibility state: `symtab`, `varpool_node`, `cgraph_node`, COMDAT/public/external visibility and partition flags.

## Risks and Edge Cases

- Many transforms are only legal when VDEF/VUSE state exists in SSA form. Several helpers explicitly bail out when `!gimple_vdef` or `!gimple_vuse` under `gimple_in_ssa_p(cfun)`.
- Constructor/reference folding must not introduce references to symbols unavailable in the current LTO partition or COMDAT/visibility context.
- Memory-op folding is alignment- and target-sensitive. It avoids transformations for reverse storage order, unsupported misaligned moves, volatile objects, out-of-bounds copies, and type modes with problematic precision.
- String folds depend on null termination. Unterminated arrays are detected and often suppress folding while emitting or deferring warnings.
- Fortified `_chk` simplifications rely on range/object-size proofs; unsafe or unknown bounds intentionally prevent replacement with unchecked variants.
- `__builtin_clear_padding` assumes 8-bit host and target chars, rejects or diagnoses VLAs/flexible arrays in some contexts, and contains special handling for bit-fields, unions, extended real formats, `_BitInt`, endianness, and large arrays.
- Devirtualization can alter call targets, call types, LHS usage, and noreturn behavior. It must preserve or repair SSA names for eliminated LHS values.
- Pattern replacement refuses to introduce new uses of SSA names that occur in abnormal PHIs unless the old statement already used the same SSA name.
- Flow-sensitive comparison simplification temporarily clears SSA flow-sensitive info and must restore it on all exits.
- The field-comparison combiner is highly layout-sensitive: it rejects volatile/out-of-bounds references, nonconstant bit positions/sizes, unsupported conversions/shifts, and cases where fields cross unsupported alignment boundaries.

## Unresolved Cross-Chunk References

- `fold_truth_andor_for_ifcombine` starts at line 8257 but continues past line 8328. Its final control flow, return conditions, load-combination logic, and interactions with `build_split_load`/`reuse_split_load` must be read in the next chunk.
- Forward declarations for `or_comparisons_1`, `or_var_with_comparison`, and `or_var_with_comparison_1` are present in this chunk, but their definitions appear after this range.
- Several APIs called here are defined elsewhere in GCC or later in this file, including later `gimple_build` helpers, deeper constant-to-statement folding functions, virtual method lookup helpers, and nonnegative/integer-valued-real predicates.
- The behavior of generic match.pd simplifications used by `gimple_simplify` and `maybe_fold_comparisons_from_match_pd` is external to this file and should be correlated with generated match code when analyzing exact simplification coverage.
