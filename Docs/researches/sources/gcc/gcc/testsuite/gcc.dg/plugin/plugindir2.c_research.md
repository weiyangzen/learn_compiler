# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/plugindir2.c

## Purpose
This variant of the plugin-directory test checks short-name expansion for `-fplugin=foo` when compiling with `-save-temps`. It ensures plugin lookup behavior is consistent across this compile mode.

## Important APIs/Data Structures
There is no source code. The meaningful interface is the combination of `-save-temps -c -fplugin=foo` and the pruned inaccessible-plugin diagnostic.

## Control Flow
The compiler resolves the short plugin name while also preparing to save intermediate files. The testcase confirms that the plugin lookup path still uses the default plugin directory and emits the same inaccessible-file failure mode.

## Dependencies
It depends entirely on GCC driver/plugin loader behavior. Host shared-library suffix differences are abstracted by the regular expression in `dg-prune-output`.

## Integration Points
This is another driver-layer regression in the plugin testsuite, complementing the plain compile and preprocess variants.

## Risks
Because the source file is empty, any failure is in driver behavior, not language semantics. Diagnostic wording or temp-file policy changes could require testsuite updates.

## Test/Build Signals
The expected build signal is the same pruned inaccessible plugin diagnostic as `plugindir1.c`, now under `-save-temps`. No runtime behavior is relevant.

