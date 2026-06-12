# Research: sources/gcc/gcc/gimple.cc

## Purpose

`gimple.cc` is a central implementation file for GCC’s GIMPLE IR support layer. It provides low-level tuple sizing and allocation, statement constructors for many GIMPLE forms, sequence manipulation, statement copying, location annotation, side-effect and trap classification, builtin/call-property queries, type/alias helpers, switch-label preprocessing, and a small selftest suite.

Within the listed file set, this is the operational core that turns the declarative statement code list from `gimple.def` into usable runtime tables and then builds most of the utility layer that higher passes call when constructing, cloning, querying, or classifying GIMPLE.

## Important APIs and data structures

- Runtime tables derived from declarative metadata:
  - `gimple_ops_offset_[]`
  - `gsstruct_code_size[]`
  - `gimple_code_name[]`
  - `gss_for_code_[]`
- Allocation/statistics:
  - `size_t gimple_size (enum gimple_code code, unsigned num_ops)`
  - `void gimple_init (gimple *g, enum gimple_code code, unsigned num_ops)`
  - `gimple *gimple_alloc (enum gimple_code code, unsigned num_ops MEM_STAT_DECL)`
  - `uint64_t gimple_alloc_counts[]`, `gimple_alloc_sizes[]`
- Statement builders for core IR:
  - `gimple_build_return`
  - `gimple_build_call`, `gimple_build_call_vec`, `gimple_build_call_valist`
  - `gimple_build_call_internal`, `gimple_build_call_internal_vec`
  - `gimple_build_call_from_tree`
  - `gimple_build_assign` overloads
  - `gimple_build_cond`, `gimple_build_cond_from_tree`
  - `gimple_build_label`, `gimple_build_goto`, `gimple_build_nop`
  - Builders for catch/filter/try/transaction/debug/OpenMP/switch/assume nodes
- Sequence and location utilities:
  - `gimple_seq_add_stmt`, `gimple_seq_add_seq`, and `_without_update` variants
  - `annotate_all_with_location`, `annotate_all_with_location_after`
  - `gimple_seq_copy`, `gimple_seq_set_location`, `gimple_seq_discard`
- Mutation/copy helpers:
  - `gimple_assign_set_rhs_from_tree`
  - `gimple_assign_set_rhs_with_ops`
  - `gimple_get_lhs`, `gimple_set_lhs`
  - `gimple_copy`
  - `gimple_move_vops`
- Call and semantic classification:
  - `gimple_call_same_target_p`
  - `gimple_call_flags`
  - `gimple_call_fnspec`
  - `gimple_call_arg_flags`, `gimple_call_retslot_flags`, `gimple_call_static_chain_flags`, `gimple_call_return_flags`
  - `gimple_call_nonnull_result_p`, `gimple_call_nonnull_arg`
  - `gimple_call_builtin_p` overloads
  - `gimple_call_combined_fn`
  - `gimple_inexpensive_call_p`
- Statement property helpers:
  - `gimple_assign_copy_p`, `gimple_assign_ssa_name_copy_p`, `gimple_assign_unary_nop_p`, `gimple_assign_load_p`
  - `gimple_has_side_effects`
  - `gimple_could_trap_p`, `gimple_assign_rhs_could_trap_p`
  - `gimple_asm_clobbers_memory_p`
  - `nonfreeing_call_p`, `nonbarrier_call_p`
  - `infer_nonnull_range*`
- Type/alias/switch helpers:
  - `get_gimple_rhs_num_ops`
  - `gimple_compare_field_offset`
  - `gimple_signed_type`, `gimple_unsigned_type`
  - `gimple_get_alias_set`
  - `sort_case_labels`, `preprocess_case_label_vec_for_gimple`
- Selftests:
  - `selftest::gimple_cc_tests`

## Control flow

The file is organized in broad functional clusters rather than one single algorithm:

1. Metadata initialization.
   Macros over `gsstruct.def` and `gimple.def` generate tables for operand offsets, structure sizes, printable names, and structure-class mapping. This is the bridge from declarative tuple definitions to runtime lookup.

2. Allocation and statement construction.
   `gimple_alloc` computes tuple size, updates optional statistics, allocates GC-managed memory, and initializes the tuple. The many `gimple_build_*` functions then populate statement-specific fields. Constructors generally follow a consistent pattern: allocate, set subcode/flags, fill operands, and attach optional child sequences or clause trees.

3. Sequence operations.
   Helpers such as `gimple_seq_add_stmt`, `gimple_seq_add_seq`, and their no-update variants append statements or sequences using `gimple_stmt_iterator`. Location annotation helpers then walk those sequences to propagate source positions.

4. Semantic query and mutation support.
   The middle of the file provides routines that inspect call targets, derive effect flags from declarations/types/internal functions, infer non-nullness, detect side effects or trapping behavior, compare field offsets, and update assignment RHS layouts. `gimple_assign_set_rhs_with_ops` is notable because it may reallocate the statement if the new RHS arity exceeds the old operand capacity.

5. Deep copying.
   `gimple_copy` performs a structural clone. It shallow-copies the base tuple, deep-copies nested statement sequences for substatement-bearing forms, unshares tree operands, preserves memory SSA vops, and resets use-op vectors so later operand rebuilding can occur safely.

6. Miscellaneous IR normalization helpers.
   Functions like `preprocess_case_label_vec_for_gimple` sanitize switch labels into a GIMPLE-friendly canonical form and synthesize defaults when the label set covers the full index range.

7. Selftests.
   Under `CHECKING_P`, the file constructs simple assignments, returns, and no-ops and verifies their pretty-printed forms and key accessor behavior.

## Dependencies

- Core IR headers: `tree.h`, `gimple.h`, `ssa.h`, `gimple-iterator.h`, `gimple-walk.h`
- Call and CFG ecosystem: `cgraph.h`, `calls.h`, `internal-fn.h`
- Type/alias/folding support: `alias.h`, `fold-const.h`, `stor-layout.h`, `langhooks.h`
- EH, gimplification, and target hooks: `tree-eh.h`, `gimplify.h`, `target.h`
- Builtins and attributes: `builtins.h`, `attribs.h`, `attr-fnspec.h`
- Sanitizers and IPA analyses: `asan.h`, `ubsan.h`, `ipa-modref-tree.h`, `ipa-modref.h`
- Diagnostics and pretty-printing: `diagnostic.h`, `gimple-pretty-print.h`
- Selftest framework: `selftest.h`
- Table generation input: `gimple.def`, `gsstruct.def`, `all-tree.def`

This file sits near the center of GCC’s middle-end dependency graph. It is not self-contained; it codifies conventions established across the IR, attribute, builtins, IPA, and target subsystems.

## Integration points

- `gimple.def` feeds `gimple_code_name[]` and `gss_for_code_[]`.
- `gimple-walk.cc` uses APIs and accessor conventions defined by `gimple.h` and utility routines from this file indirectly.
- Optimization passes use the `gimple_build_*` family to construct IR and the classification helpers to reason about effects and legality.
- IPA/modref analyses contribute to `gimple_call_arg_flags`, `gimple_call_retslot_flags`, and `gimple_call_static_chain_flags`.
- Diagnostics and debug infrastructure consume source locations and pretty-printer output produced or validated here.
- GCC selftests call `selftest::gimple_cc_tests` in checking builds.

## Risks

- The file is a convergence point for many statement kinds. When `gimple.def` grows or tuple layouts change, the constructor/query/copier logic here must stay synchronized.
- `gimple_copy` contains many statement-specific branches. Missing a new substatement-bearing code or operand field can produce shallow copies or stale sharing bugs.
- Several helpers encode semantic policy, not just structure, for example side-effect classification, builtin compatibility, alias-set canonicalization, and non-null inference. Incorrect policy changes here can alter optimization behavior broadly.
- `gimple_assign_set_rhs_with_ops` can reallocate statements in-place from the caller’s perspective. Clients that cache raw statement pointers across this operation must respect iterator-based replacement semantics.
- Some logic is deliberately conservative or heuristic, such as trap detection and nonbarrier/nonfreeing classification; downstream passes may silently depend on that conservatism.

## Test/build signals

- This file has direct selftests under `#if CHECKING_P`, covering:
  - single-value assignment construction
  - binary assignment construction
  - `GIMPLE_NOP`
  - returns with and without values
  - pretty-printing via `pp_gimple_stmt_1`
- Build-time table generation is a strong signal: inconsistencies between `gimple.def`, `gsstruct.def`, `all-tree.def`, and tuple access logic should fail compilation.
- Optional allocation statistics can be dumped with `dump_gimple_statistics`, which is useful as an instrumentation signal rather than a correctness test.
- Much of the rest of the file is indirectly validated by the broader GCC testsuite because almost every middle-end pass depends on constructors, copy semantics, and call classification behaving correctly.
