# Research: sources/gcc/gcc/alias.cc

## Purpose
`alias.cc` is GCC's core RTL and tree-based alias analysis implementation. It combines type-based alias analysis (TBAA), alias-set graph construction, register base-value tracking for RTL memory references, and dependence queries used by later optimization and scheduling passes.

## Important APIs/Data Structures
- `alias_set_entry`: per-alias-set node storing the set id, whether it implicitly aliases set 0, pointer-specialization flags, and a transitive `children` map of subset alias sets.
- Global alias-set state:
  - `vec<alias_set_entry *, va_gc> *alias_sets`
  - `alias_stats` counters for oracle query categories
  - cached special sets such as `varargs_set` and `frame_set`
- Register/value tracking state:
  - `reg_base_value`, `new_reg_base_value`, `old_reg_base_value`
  - `reg_known_value`, `reg_known_equiv_p`
  - `arg_base_value`, `unique_id`, `reg_seen`, `copying_arguments`
- Tree/TBAA entry points:
  - `get_alias_set`
  - `get_deref_alias_set`
  - `reference_alias_ptr_type`
  - `alias_ptr_types_compatible_p`
  - `record_alias_subset`
  - `record_component_aliases`
- Alias/dependence queries:
  - `alias_set_subset_of`
  - `alias_sets_conflict_p`
  - `alias_sets_must_conflict_p`
  - `objects_must_conflict_p`
  - `nonoverlapping_memrefs_p`
  - `memory_modified_in_insn_p`
  - `may_alias_p`, `true_dependence`, `anti_dependence`, `output_dependence`

## Control Flow
- TBAA setup starts in `get_alias_set`, which normalizes expressions/types, consults `lang_hooks`, handles incomplete/structural/LTO cases, special-cases arrays, vectors, and pointers, allocates new alias sets, and records component subsets for aggregates.
- Alias conflict checks flow through `alias_sets_must_conflict_p` for trivial positives, then `alias_sets_conflict_p` for subset/DAG checks and the special "universal pointer" behavior around `void *`.
- Aggregate alias propagation runs through `record_component_aliases`, which walks fields and recursively injects subset relationships, with extra handling for pointer fields during non-ODR LTO merging.
- RTL base-value analysis begins in `init_alias_target` and `init_alias_analysis`. The latter iterates basic blocks in reverse postorder, repeatedly scanning stores and `REG_NOALIAS` notes, deriving stable base identities with `find_base_value` and `record_set`, and filling `reg_known_value` from `REG_EQUAL`/`REG_EQUIV` notes and simple one-definition expressions.
- Later dependence checks canonicalize addresses with `canon_rtx`, compare base objects/offsets, and use the accumulated type and base-value facts to answer memory overlap questions.

## Dependencies
- Tree/GIMPLE/TBAA machinery from `tree.h`, `gimple.h`, `gimple-ssa.h`, `fold-const.h`, `langhooks.h`.
- RTL and backend interfaces from `rtl.h`, `emit-rtl.h`, `target.h`, `tm_p.h`, `rtl-iter.h`.
- Dataflow and CFG support from `df.h`, `cfganal.h`.
- IPA/callgraph hooks from `cgraph.h`, `ipa-utils.h`.
- Constant/value reasoning via `cselib.h`.

## Integration Points
- `alias.h` exports the public interface consumed by the middle end and RTL optimizers.
- `get_alias_set` and `get_deref_alias_set` feed MEM alias-set assignment and tree alias reasoning.
- `init_alias_analysis` and `end_alias_analysis` bracket per-function RTL analysis phases.
- `memory_modified_in_insn_p` and dependence helpers support schedulers and motion passes deciding whether memory operations can be reordered.
- `dump_alias_stats_in_alias_c` exposes instrumentation for diagnostics or developer analysis.

## Risks
- The pointer alias model intentionally deviates from strict language rules to treat `void *` as a universal pointer type; this improves practicality but can hide precision tradeoffs.
- Alias-set transitive closure is stored eagerly in `children`, so correctness depends on consistently using `record_alias_subset` instead of ad hoc graph mutation.
- `init_alias_analysis` uses a bounded fixed-point loop (`MAX_ALIAS_LOOP_PASSES`), which prevents nontermination but can leave precision on the table for deep assignment chains.
- Structural-type and LTO special cases are subtle; mistakes here can cause false negatives across merged types.
- Many paths fall back to alias set 0 or `true` answers when information is incomplete, biasing toward safety over optimization.

## Test/Build Signals
- Built unconditionally in GCC's middle-end/backend path; no file-local `#if` guard.
- Heavily instrumented with `gcc_assert`/`gcc_checking_assert`, indicating reliance on checking builds for invariant validation.
- Uses `timevar_push/pop (TV_ALIAS_ANALYSIS)` and query statistics, showing performance and observability matter.
- No selftests are embedded in this file; validation is mostly through checking builds, regression suites, and statistics dumps.
