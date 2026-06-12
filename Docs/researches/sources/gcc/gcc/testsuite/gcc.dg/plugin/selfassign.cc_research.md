# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/selfassign.cc

## Purpose
This plugin implements an SSA-based analysis pass that warns about self-assignment statements. It also supports plugin arguments to enable or disable the analysis and to decide whether overloaded `operator=` calls should be checked.

## Important APIs/Data Structures
Key helpers are `get_real_ref_rhs`, which unwraps SSA names and temporary definitions to the underlying reference; `get_non_ssa_expr`, which reconstructs a readable expression tree for diagnostics; `compare_and_warn`, which uses `operand_equal_p` and `warning_at`; and `warn_self_assign`, which handles both gimple assignments and optionally `operator=` calls. The pass class `pass_warn_self_assign` derives from `gimple_opt_pass` and is registered after the `ssa` pass using `register_pass_info`.

## Control Flow
`plugin_init` version-checks the compiler, parses plugin arguments (`check-operator-eq`, `no-check-operator-eq`, `enable`, `disable`), and conditionally registers the pass. When the pass executes for a function, it iterates every basic block and statement, calling `warn_self_assign`. That helper inspects single-assignment gimple statements or `operator=` calls, normalizes both sides, compares them for pure structural equality, and emits either a specific `%qE is assigned to itself` warning or a generic fallback if the expression cannot be reconstructed cleanly.

## Dependencies
The plugin depends on a wide range of GCC middle-end headers: gimple APIs, SSA metadata, folding helpers, pass infrastructure, diagnostics, and plugin version checks. It requires SSA form (`PROP_ssa`) and optimization to be meaningful.

## Integration Points
This file is the engine behind `self-assign-test-1.c` and `self-assign-test-2.c`. It integrates with GCC by inserting a custom GIMPLE pass after SSA construction, where temporary-def analysis can recover self-assignments that are obscured in lowered form.

## Risks
Expression reconstruction is necessarily partial, and unsupported tree codes fall back to a generic warning or no warning, which can limit coverage. The plugin also uses structural equality only; it does not attempt deeper alias reasoning. Because it depends on GCC’s SSA and gimple internals, it may require maintenance as those APIs evolve.

## Test/Build Signals
Success is visible through downstream warnings on self-assignment cases when enabled, and silence when disabled. Unknown arguments are ignored with warnings, providing an additional configuration signal during plugin load.

