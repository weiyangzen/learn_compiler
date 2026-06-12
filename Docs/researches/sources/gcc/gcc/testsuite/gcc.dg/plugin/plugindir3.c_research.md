# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/plugindir3.c

## Purpose
This testcase verifies short plugin-name expansion in preprocessing mode. It checks that `-fplugin=foo` is resolved during `dg-do preprocess` using the default plugin search directory.

## Important APIs/Data Structures
No code is present; the key interface is the plugin loader triggered during preprocessing. The pruned diagnostic again references an inaccessible expanded plugin filename.

## Control Flow
The driver attempts plugin resolution before or during preprocessing, fails to find `foo`, and emits the expected diagnostic. The file exists only to bind that behavior to a DejaGnu test.

## Dependencies
It depends on GCC’s preprocessing path still honoring plugin loading and on platform-specific library suffix handling in the diagnostic regex.

## Integration Points
This complements the compile-mode plugindir tests by showing that preprocessing-only invocations go through the same short-name expansion path.

## Risks
Any divergence between compile and preprocess plugin-loading logic could make this fail independently. Since the test has no semantic content, it only covers loader behavior.

## Test/Build Signals
The intended signal is the pruned inaccessible-plugin diagnostic during preprocessing. There is no generated runtime artifact.

