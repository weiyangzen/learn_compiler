# Research: sources/gcc/gcc/tree-into-ssa.h

## Purpose
`tree-into-ssa.h` is the public interface for GCC's SSA construction and incremental SSA update support. It exposes the small set of entry points that other middle-end files use to query or repair reaching definitions without depending on the internal renamer implementation in `tree-into-ssa.cc`.

## Important APIs and Data Structures
The header exports the operational API:
- `get_current_def(tree)` and `set_current_def(tree, tree)` for current reaching-def state.
- `delete_update_ssa()` and `update_ssa(unsigned)` for lifecycle and execution of incremental SSA repair.
- `create_new_def_for(tree, gimple *, def_operand_p)` for creating a replacement SSA name and recording the mapping.
- `mark_virtual_operands_for_renaming`, `mark_virtual_operand_for_renaming`, and `mark_virtual_phi_result_for_renaming` for memory-SSA related rewrites.
- `need_ssa_update_p`, `name_registered_for_update_p`, and `release_ssa_name_after_update_ssa` for coordination with clients that mutate IR.

It also exposes `bitmap names_to_release`, which is a notable design signal: some update-SSA state is intentionally shared across translation units rather than fully encapsulated.

The rest of the declarations are debug/dump hooks: `dump_defs_stack`, `dump_currdefs`, `dump_tree_ssa`, `dump_tree_ssa_stats`, `dump_var_infos`, `dump_names_replaced_by`, and `dump_update_ssa`, each with a matching `debug_*` helper.

## Control Flow
This header does not implement control flow itself, but it defines the contract used by client passes:
1. A pass that inserts new defs typically calls `create_new_def_for` at each changed definition site.
2. If the pass invalidates virtual defs or PHIs, it marks them with one of the `mark_virtual_*_for_renaming` helpers.
3. The pass checks `need_ssa_update_p` or unconditionally calls `update_ssa(...)` with the appropriate update mode.
4. Once repair completes, temporary SSA names can be released via `release_ssa_name_after_update_ssa`.

That workflow makes this header a coordination layer between transformation passes and the SSA renamer.

## Dependencies
The declarations depend on GCC core IR types such as `tree`, `gimple`, `gphi`, `def_operand_p`, `bitmap`, and `struct function`. The header intentionally stays thin and avoids including implementation-only details like renamer data structures, keeping compile-time coupling lower than the `.cc` file.

## Integration Points
Any pass that edits GIMPLE definitions, PHIs, or virtual operands can include this header. In the listed source set, `tree-loop-distribution.cc` is a concrete consumer: after restructuring loops and possibly deleting loop bodies, it calls `mark_virtual_operands_for_renaming` and then repairs SSA through loop-closed SSA/update-SSA paths. The debugging APIs also integrate with GCC's dump infrastructure so developers can inspect renaming state around a failing transformation.

## Risks
The interface is compact but easy to misuse. The header does not encode when a caller must use `TODO_update_ssa`, `TODO_update_ssa_no_phi`, or other update flags, so correctness depends on pass authors understanding SSA invariants. The exposed global `names_to_release` also means clients can become coupled to nontrivial lifetime rules. This is an API where sequencing errors matter more than type errors.

## Test and Build Signals
The presence of many `dump_*` and `debug_*` hooks suggests this interface is exercised indirectly through GCC selftests, regression suites, and dump-based debugging rather than isolated unit tests. Build-wise, the header is a core middle-end contract: any breakage here would fan out broadly into passes that transform SSA-form GIMPLE.
