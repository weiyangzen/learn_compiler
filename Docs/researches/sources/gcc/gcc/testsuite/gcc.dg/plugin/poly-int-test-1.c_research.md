# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/poly-int-test-1.c

## Purpose
This trivial source is the driver used to load the various `poly-int-*_plugin.cc` plugins. Its only job is to create a compilable translation unit so plugin initialization can run the internal numeric tests.

## Important APIs/Data Structures
The file defines only `main`. There are no meaningful local APIs or data structures; the real work occurs in plugin `plugin_init` functions.

## Control Flow
`main` returns `0` immediately. All interesting behavior happens during compilation when the selected plugin is loaded and executes its tests.

## Dependencies
It depends on the surrounding test harness supplying one of the poly-int plugins and compiling with `-O`. There are no header dependencies.

## Integration Points
The file is a passive harness for the poly-int plugin family. It gives those plugins a stable translation unit in which to run unit-style assertions at load time.

## Risks
Because the source is intentionally minimal, it covers only plugin initialization, not pass-pipeline or code-generation interactions. That narrowness is acceptable for this selftest pattern.

## Test/Build Signals
Success is silent compilation with the chosen plugin loaded. Any plugin assertion failure manifests during the build, not at runtime.

