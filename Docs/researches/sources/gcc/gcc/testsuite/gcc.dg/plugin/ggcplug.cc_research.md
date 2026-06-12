# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/ggcplug.cc

## Purpose
- Tests plugin hooks around GCC garbage collection by registering counters on GGC lifecycle events and optionally providing an extra root table.
- It is an event-registration plugin rather than a pass.

## Important APIs/Data Structures
- Important APIs are `register_callback` for `PLUGIN_GGC_START`, `PLUGIN_GGC_MARKING`, `PLUGIN_GGC_END`, and `PLUGIN_REGISTER_GGC_ROOTS`, plus shared `increment_callback`.
- State is carried in static counters and the extra-root table `our_xtratab`.

## Control Flow
- `plugin_init` version-checks GCC, iterates plugin arguments, and conditionally registers GGC callbacks or the extra-root table.
- Each callback invocation simply increments the associated counter, while malformed `key=value` usage triggers a warning about a superfluous value.

## Dependencies
- Depends on GCC plugin argument parsing, GGC event hooks, and diagnostics for reporting malformed options.
- No pass-manager integration is used.

## Integration Points
- Direct producer for the workload file `ggcplug-test-1.c`, with final behavior further shaped by external plugin arguments supplied by the testsuite.
- Also serves as an example of plugin-side registration of extra GC roots.

## Risks
- The counters are internal only, so without external inspection the harness mostly proves that registration does not crash.
- GGC event frequency can vary with compiler behavior, which makes exact counting awkward.

## Test/Build Signals
- Contains `/* { dg-options "-O" } */` and standard `plugin_default_version_check` handling.
- Success is visible either through clean registration or warnings for superfluous `=value` argument forms.
