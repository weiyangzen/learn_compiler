# Research: sources/gcc/gcc/ipa-comdats.cc

## Purpose
`ipa-comdats.cc` implements a small interprocedural pass that localizes static symbols into COMDAT groups when analysis can prove the symbol is used exclusively by one COMDAT group. The optimization reduces dead retained code in cases where one translation unit’s copy of a COMDAT is discarded in favor of another copy, but helper statics otherwise remain outside the discarded group.

## Important APIs/Data Structures
- `propagate_comdat_group(symtab_node *, tree, hash_map<symtab_node *, tree> &)`: computes the lattice merge for one symbol by examining referrers, aliases, callers, inline clones, and thunks.
- `enqueue_references(symtab_node **, symtab_node *)`: enqueues dependent symbols for reprocessing by linking them through `symtab_node::aux`.
- `set_comdat_group` and `set_comdat_group_1`: callbacks used to assign the final COMDAT group to a symbol and its aliases/thunks.
- `ipa_comdats()`: the main pass driver.
- Core data structures:
  - `hash_map<symtab_node *, tree> map` stores lattice values per symbol
  - `hash_map<tree, symtab_node *> comdat_head_map` maps a group identifier to an existing group head
  - `symtab_node::aux` is reused as a queue link
  - lattice values are `NULL` for top, a group `tree` for a known COMDAT, and `error_mark_node` for bottom/non-localizable
- Pass wrapper:
  - `pass_data_ipa_comdats`
  - `pass_ipa_comdats`
  - `make_pass_ipa_comdats`

## Control Flow
- Initialization scans all defined symbols.
  - Existing COMDAT members seed `map` with their current group and are marked visited.
  - Externally visible, forced-output, asm-referenced, cross-partition, volatile, user-sectioned, constructor/destructor, or similar non-localizable symbols are mapped to `error_mark_node`.
  - Remaining eligible definitions are pushed onto the work queue via `aux`.
- If no COMDAT groups exist at all, the pass clears `aux` fields and exits early.
- The worklist loop repeatedly:
  - pops a symbol
  - reads its current lattice value from `map`
  - skips bottom symbols
  - calls `propagate_comdat_group` to merge information from all referrers and callers
  - if the value changed, updates `map`, enqueues referenced dependents with `enqueue_references`, and revisits as needed
- `propagate_comdat_group` recursively walks aliases, normalizes inline clones to their `inlined_to` owner, follows thunk constraints, and drops to bottom if conflicting groups or mixed variable/function symbol types are observed.
- Finalization walks all defined symbols again and assigns computed groups to eligible non-grouped real symbols, propagating the chosen group to aliases and thunks through callback walkers. Optional dump output records each localization.
- The pass gate returns `HAVE_COMDAT_GROUP`, so the optimization only runs on targets that support COMDAT groups.

## Dependencies
- Includes GCC pass infrastructure and symbol-table/callgraph headers: `tree-pass.h` and `cgraph.h`, plus core tree/system headers.
- Depends on `symtab_node`, `cgraph_node`, `ipa_ref`, and `cgraph_edge` APIs for graph traversal and group assignment.
- Relies on COMDAT-capable target configuration through `HAVE_COMDAT_GROUP`.
- Assumes prior passes have removed unreachable functions or otherwise left the symbol graph in a consistent state; the final `gcc_assert (val)` makes that assumption explicit.

## Integration Points
- Integrates into the IPA pass pipeline as pass name `"comdats"`.
- Operates directly on GCC’s global symbol table and callgraph rather than on per-function GIMPLE.
- Uses symbol-table callbacks `call_for_symbol_thunks_and_aliases` and `call_for_symbol_and_aliases` to keep aliases and thunks synchronized with group assignments.
- Produces dump output through `dump_file`, making it observable in compiler dump workflows.

## Risks
- The lattice is intentionally simple. Conflicts immediately collapse to `error_mark_node`, so precision is limited and profitable cases can be missed.
- The pass reuses `symtab_node::aux` as queue state. Any unexpected concurrent use of `aux` would conflict, so cleanup discipline matters.
- Mixed function/variable references are treated as unsupported and forced to bottom, leaving optimization opportunities on the table.
- The pass assumes unreachable symbols should have been cleaned earlier. If that invariant fails, the final assertion trips.
- Recursive alias and inline-clone traversal makes correctness sensitive to callgraph normalization rules.

## Test/Build Signals
- Build-time signal is modest; the code is structurally straightforward and mostly uses established GCC graph APIs.
- Functional validation depends on IPA/comdat test coverage:
  - dead-code elimination behavior when duplicate COMDATs are discarded
  - correct preservation of aliases, thunks, and inline-clone relationships
  - absence of illegal grouping across variable/function boundaries or externally visible symbols
- Dump-file inspection is a useful manual signal because the pass emits explicit “Localizing symbol” records when it acts.
