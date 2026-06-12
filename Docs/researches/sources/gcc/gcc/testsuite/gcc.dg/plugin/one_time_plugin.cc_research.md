# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/one_time_plugin.cc

## Purpose
This plugin verifies that a pass inserted into GCC’s pass manager is inserted and executed exactly once. It acts as a guard against duplicate registration or unexpected re-execution of the same pass instance.

## Important APIs/Data Structures
The plugin defines `pass_data_one_pass`, a `one_pass` class derived from `gimple_opt_pass`, and a per-instance `counter`. `register_pass_info` and `PLUGIN_PASS_MANAGER_SETUP` are used to insert the pass after the `cfg` pass. `execute` prints `Executed more than once` if called more than once on the same pass object.

## Control Flow
`plugin_init` constructs `register_pass_info`, pointing at `make_one_pass(g)` and inserting after `cfg`. The pass’s `gate` always returns true. On each `execute`, the pass checks `counter`, prints a message if it has already run, increments the counter, and returns 0.

## Dependencies
The plugin depends on GCC’s pass infrastructure headers such as `gimple.h`, `tree-pass.h`, `context.h`, and many core middle-end headers. It does not perform version checking, so it assumes ABI compatibility with the compiler under test.

## Integration Points
It is paired with `one_time-test-1.c`, which provides a trivial translation unit for the pass pipeline. The plugin’s only observable interface is diagnostic text printed on failure.

## Risks
Because the plugin uses a stateful pass object, changes in how GCC clones or reuses pass instances could affect the interpretation of the counter. The absence of version checking also makes the code more brittle across compiler changes than some other plugins in this directory.

## Test/Build Signals
Success is no output. Failure is explicit stdout text `Executed more than once`. The plugin therefore turns pass-manager behavior into a simple textual oracle.

