# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/start_unit-test-1.c

## Purpose
This trivial source drives the `start_unit_plugin.cc` callback test. It exists so the plugin can verify that `PLUGIN_START_UNIT` fires after frontend initialization and before the compilation unit finishes.

## Important APIs/Data Structures
The file contains only `main`. The actual APIs under test are the plugin callbacks registered by the companion plugin.

## Control Flow
`main` returns `0` immediately. Compilation of the unit is enough to cause the plugin’s start-unit and finish-unit callbacks to run.

## Dependencies
It depends on the testsuite loading `start_unit_plugin.cc` and compiling with `-O`. No source-level headers or special constructs are required.

## Integration Points
This is a passive harness for plugin callback ordering and state initialization checks. It gives the plugin a normal translation unit so it can create and later validate an artificial global declaration.

## Risks
The source itself offers no semantic complexity, so it only covers callback timing, not interactions with richer source constructs. That simplicity is intentional for isolating plugin behavior.

## Test/Build Signals
Success is silence from the plugin. Failure would appear as plugin-printed messages such as `fake_var not created` or type/property mismatches.

