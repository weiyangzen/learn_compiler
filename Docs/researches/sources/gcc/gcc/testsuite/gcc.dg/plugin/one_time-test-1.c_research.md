# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/one_time-test-1.c

## Purpose
This minimal source exists to drive the `one_time_plugin.cc` pass-insertion test. It provides a trivial translation unit so the plugin can verify that its inserted pass is invoked exactly once.

## Important APIs/Data Structures
The file contains only `main`. There are no meaningful local data structures; the real API under test is the pass manager setup performed by the companion plugin.

## Control Flow
`main` returns `0` immediately. The interesting control flow is entirely in the GCC pass pipeline, not in the source program.

## Dependencies
It depends on the plugin being loaded by the testsuite and on optimization being enabled via `-O`, since the plugin inserts relative to the `cfg` pass.

## Integration Points
The source integrates with `one_time_plugin.cc` as a passive driver. It is just enough code to trigger normal pass execution once and expose any duplicate insertion bugs.

## Risks
Because the source itself is trivial, any failure here is almost certainly a plugin or pass-manager issue, not a source-language issue. That simplicity is intentional but means the test covers only the single-pass invocation property.

## Test/Build Signals
Expected signal is silence: the plugin prints `Executed more than once` only on failure. Successful compilation under `-O` with no such output indicates the pass ran once.

