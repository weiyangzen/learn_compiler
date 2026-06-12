# Research: sources/gcc/gcc/passes.cc

## Purpose

`passes.cc` is GCC’s central pass-management implementation. It builds the pass tree from generated pass-instance metadata, registers passes with dump infrastructure, executes passes and nested pass lists, coordinates IPA and local-pass workflows, supports plugin pass insertion, manages pass enable/disable overrides, maintains pass-related profiling statistics, and provides dump/reporting utilities around the optimization pipeline.

## Important APIs and Data Structures

- `opt_pass` default methods:
  - `clone()` and `set_pass_param()` intentionally fail unless a pass overrides them.
  - `gate()` defaults to `true`.
  - `execute()` defaults to no-op.
- `current_pass` is global state used by diagnostics, dumps, plugins, and crash reporting.
- `pass_manager` methods implemented here include:
  - construction/destruction,
  - `set_pass_for_id`, `get_pass_for_id`,
  - dump registration and naming,
  - pass lookup by name,
  - plugin-driven `register_pass`,
  - `dump_passes`, `dump_profile_report`,
  - `execute_early_local_passes`, `execute_pass_mode_switching`,
  - `finish_optimization_passes`.
- `uid_range` and the `enabled_pass_uid_range_tab` / `disabled_pass_uid_range_tab` vectors support `-fenable-*` and `-fdisable-*` controls by pass ID, cgraph UID range, or assembler name.
- `pass_list_node` tracks plugin-inserted pass instances until dump-file registration can happen safely.
- Generated macros over `pass-instances.def` create and wire all concrete pass instances and subpass nesting.
- IPA execution helpers include `execute_ipa_summary_passes`, `execute_all_ipa_transforms`, `execute_ipa_pass_list`, `ipa_write_summaries`, `ipa_read_summaries`, and their optimization-summary variants.
- Verification/cleanup helpers include `execute_todo`, `execute_function_todo`, `verify_curr_properties`, `update_properties_after_pass`, and `verify_interpass_invariants`.

## Control Flow

At startup, `pass_manager::pass_manager` zeroes all generated pass-instance members, initializes `pass_lists`, expands `pass-instances.def` under construction macros, and builds the top-level pass trees and nested subpass chains. It then registers dump files for every pass in all five top-level lists. The same generated metadata that created members in `pass_manager.h` is used here to instantiate passes with `make_<pass>` factories and clone additional instances when required.

During normal compilation, execution flows through `execute_one_pass`. It asserts the expected function/IPA context, evaluates the pass gate, applies explicit `-fenable`/`-fdisable` overrides and plugin gate overrides, handles `startwith` skipping, opens dump files, performs pre-pass TODO work, verifies required properties, calls `pass->execute`, updates function properties, runs post-pass TODOs and IL verification, accounts profile statistics, dumps output if requested, schedules IPA transforms for later per-function execution when necessary, processes newly created functions, closes dumps, and optionally triggers garbage collection.

Nested execution is split by pass kind. `execute_pass_list_1` handles GIMPLE/RTL sibling chains recursively. `execute_pass_list` wraps that and then frees dominator info if the function still has CFG data. `execute_ipa_pass_list` runs IPA or simple IPA passes, recursing either into nested IPA subpasses or into early local GIMPLE pass lists executed in topological function order. Separate IPA helpers handle summary generation, transform application, LTO summary serialization/deserialization, and statement fixups.

Plugin registration flows through `pass_manager::register_pass`. The code validates the request, searches all five top-level pass lists through `position_pass`, inserts new pass instances before/after/replacing reference passes, clones for “all instances” insertion, defers dump registration until all placements are complete, and finally registers the newly added passes with the dump manager.

Reporting and observability are also centralized here. `dump_passes` materializes canonical pass names and emits the complete hierarchical pipeline with ON/OFF status. `dump_profile_report` renders pass-by-pass profile consistency and size/time deltas. `emergency_dump_function` forces a function dump on internal compiler errors using `current_pass`.

## Dependencies

- Core compiler IR layers: GIMPLE, RTL, CFG, SSA, loops, cgraph, varpool, LTO, output, debug, diagnostics, and memory profiling headers.
- Pass metadata: `tree-pass.h`, `pass_manager.h`, generated `pass-instances.def`, and pass factory functions such as `make_pass_*`.
- Plugin and channel infrastructure: `plugin.h`, `topics/pass-events.h`, `channels.h`.
- Dump/report infrastructure: dump manager access via `context`, graph dumping, and profile-report helpers.
- Symbol-table and IPA subsystems: cgraph hooks, topological order, summary read/write, and per-function transform scheduling.

## Integration Points

- `passes.def` supplies the declarative pass ordering, while `gen-pass-instances.awk` produces `pass-instances.def`, which this file consumes in multiple macro modes.
- `pass_manager.h` declares the structures implemented here; the two files are tightly coupled.
- Every optimization pass class in GCC integrates here through `make_pass_*`, virtual `gate/execute/clone/set_pass_param`, and pass metadata fields.
- Plugins integrate here for pass insertion, gate override, pass execution callbacks, and dump usage.
- The dump manager, pass-event channels, and profile-report machinery all treat this file as the orchestrator.
- LTO and IPA flows depend on the same pass-manager execution model, so this file is a bridge between whole-program and per-function pipelines.

## Risks

- The pipeline is heavily macro-generated. Errors in `passes.def`, `pass-instances.def`, or the macro contracts can silently distort pass ordering or instance numbering.
- Global mutable state (`current_pass`, `dump_file`, `cfun`, `current_function_decl`, enable/disable tables) means reentrancy assumptions are limited; subtle context mistakes could corrupt diagnostics or pass behavior.
- Plugin insertion is structurally invasive. A buggy plugin can register unnamed passes, choose unstable insertion points, or depend on pass instance numbering behavior that is only implicitly documented here.
- The “skip until startwith pass” path mutates global compilation state manually for some RTL passes (`reload_completed`, `epilogue_completed`, cfg hooks, instruction-address setup). Any new pass that establishes similar state but is not added here could make partial-pipeline debugging invalid.
- TODO execution and verifier sequencing are correctness-critical. Missing a required TODO or misdeclaring pass properties can leave stale SSA, CFG, alias, or cgraph state that only fails much later.
- IPA transform scheduling is split: some passes execute globally, others defer per-function transforms. Bugs in this split can produce missed transformations or double application.

## Test/Build Signals

- The file is rich in `gcc_assert` and checking-build validations around pass context, property requirements, dominator state, ID bounds, and plugin insertion, making checking builds the first line of defense.
- Dump-oriented observability is strong: `dump_passes`, per-pass dumps, graph dumps, `emergency_dump_function`, and profile reports provide multiple ways to validate pass ordering and IR transitions.
- Command-line controls `-fenable-*`, `-fdisable-*`, and “startwith” behavior are directly implemented here, so regression tests for pass gating and pipeline slicing exercise this file substantially.
- Successful execution of `rtl_ssa`, SSA verification, CFG verification, loop verification, LTO summary I/O, and plugin callbacks all depend on this file sequencing TODO work correctly; failures in those subsystems often trace back to pass-manager orchestration here.
