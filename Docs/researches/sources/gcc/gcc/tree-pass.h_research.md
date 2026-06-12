# Research: sources/gcc/gcc/tree-pass.h

## Purpose

`tree-pass.h` defines the core interface for GCC’s optimization pass manager at the tree/GIMPLE, RTL, and IPA levels. It describes pass metadata, pass class hierarchies, property and TODO flag contracts, pass registration hooks, and the factory/driver declarations that let the rest of GCC construct and execute passes in the global pipeline.

## Important APIs and Data Structures

- Pass metadata and type classification:
  - `enum opt_pass_type`
  - `struct pass_data`
- Base and derived pass classes:
  - `class opt_pass`
  - `class gimple_opt_pass`
  - `class rtl_opt_pass`
  - `class ipa_opt_pass_d`
  - `class simple_ipa_opt_pass`
- Core virtual methods on `opt_pass`:
  - `clone()`
  - `set_pass_param(unsigned int, bool)`
  - `gate(function *)`
  - `execute(function *)`
- IPA-specific hooks on `ipa_opt_pass_d`:
  - `generate_summary`
  - `write_summary` / `read_summary`
  - `write_optimization_summary` / `read_optimization_summary`
  - `stmt_fixup`
  - `function_transform`
  - `variable_transform`
- Pipeline contracts:
  - `PROP_*` property flags, such as `PROP_cfg`, `PROP_ssa`, `PROP_loops`, `PROP_gimple_lomp`
  - `TODO_*` update/cleanup flags, such as `TODO_cleanup_cfg`, `TODO_update_ssa`, `TODO_rebuild_alias`
  - `PENDING_TODO_force_next_scalar_cleanup`
- Pass registration and scheduling:
  - `enum pass_positioning_ops`
  - `struct register_pass_info`
  - `register_pass(...)`
- Pass execution state and manager entry points:
  - `current_pass`
  - `execute_one_pass`
  - `execute_pass_list`
  - `execute_ipa_pass_list`
  - `execute_ipa_summary_passes`
  - `execute_all_ipa_transforms`
  - `execute_all_ipa_stmt_fixups`
- Pass factory declarations:
  - Large family of `make_pass_*` declarations, including `make_pass_parallelize_loops`

## Control Flow

- Pass-definition layer:
  - Each pass class instance embeds `pass_data` fields directly through inheritance from `opt_pass`.
  - The manager uses `gate()` to decide whether a pass or pass subtree should run and `execute()` to perform the transformation or analysis.
- Pass composition:
  - `opt_pass::sub` links conditional subpasses under a pass.
  - `opt_pass::next` links sequential siblings in the pass list.
  - `static_pass_number` provides stable dump-file naming identity across instances.
- IPA specialization:
  - `ipa_opt_pass_d` extends the base pass concept into a multi-stage lifecycle: summary generation, serialization, deserialization, per-function statement fixups, and transformation callbacks.
  - `simple_ipa_opt_pass` represents the lighter IPA case where a single execute hook is enough.
- Property/TODO protocol:
  - `properties_required`, `properties_provided`, and `properties_destroyed` describe IR preconditions and postconditions.
  - `todo_flags_start` and `todo_flags_finish` declare generic maintenance work that the pass manager should perform around the pass, such as SSA updates, CFG cleanup, alias rebuilding, or callgraph refresh.
- Registration and execution:
  - Plugins or internal code create pass objects, then insert them relative to named reference passes using `register_pass_info` or `register_pass(...)`.
  - Execution helpers declared here drive one pass, a pass list, or the separate IPA summary/transform phases.

## Dependencies

- Directly includes timing and dump infrastructure:
  - `timevar.h`
  - `dumpfile.h`
- Depends on forward declarations for major IR and graph entities:
  - `function`
  - `varpool_node`
  - `cgraph_node`
  - `lto_symtab_encoder_d`
- Assumes the surrounding GCC environment provides GIMPLE types, pass implementations, and plugin infrastructure matching the declared factory functions.

## Integration Points

- Every optimization pass in GCC ties into this interface by subclassing one of the pass base classes and supplying `pass_data`.
- The property and TODO flags connect individual passes to shared maintenance services such as SSA repair, alias rebuilding, CFG cleanup, and callgraph updates.
- Plugin registration uses `register_pass` and `register_pass_info` to splice externally defined passes into the main pipeline.
- Dumping, timing, and current-pass introspection (`current_pass`, `print_current_pass`, `dump_passes`) integrate pass execution with diagnostics and profiling tools.
- `tree-parloops.cc` in this work item depends on this header to define `pass_parallelize_loops` and its registration factory.

## Risks

- The interface is central and broad. Incorrect pass metadata or TODO flags can invalidate IR invariants far away from the pass that caused the issue.
- `clone()` semantics are subtle: passes with multiple instances must preserve any required shared or per-instance state correctly, or later executions may misbehave.
- The property system is bitmask-based and global. Misdeclaring `properties_destroyed` or failing to request needed maintenance like `TODO_update_ssa` can lead to silent miscompilations rather than immediate failures.
- The large set of `make_pass_*` declarations means signature drift between declaration and implementation is a build-time risk whenever passes are added or refactored.

## Test/Build Signals

- Build signals:
  - This header is included widely, so declaration errors or type mismatches fail many translation units quickly.
  - The long list of `make_pass_*` factories provides link-time coverage for missing pass implementations.
- Runtime/test signals:
  - Dump infrastructure is explicitly represented through pass names, `optinfo_flags`, and dump helpers like `pass_init_dump_file` / `pass_fini_dump_file`.
  - Timing integration uses `tv_id` from `pass_data`.
  - IR maintenance behavior is externally observable through TODO-driven verification, such as SSA, DF, alias, and CFG rebuild/verify actions performed by the pass manager.
