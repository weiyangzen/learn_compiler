# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/plugindir4.c

## Purpose
This test checks that `-iplugindir` overrides the default directory used for short plugin-name expansion. It verifies the resulting inaccessible-file diagnostic names the explicitly supplied directory rather than the default one.

## Important APIs/Data Structures
There is no code body. The relevant interfaces are `-iplugindir=my-plugindir` and `-fplugin=foo`, plus the expected diagnostic path `my-plugindir/foo.(so|dylib)`.

## Control Flow
During preprocessing, GCC resolves `foo` relative to `my-plugindir`, fails to load it, and reports that expanded path. The test prunes the resulting error text rather than matching it exactly.

## Dependencies
This depends on the GCC driver honoring `-iplugindir` in the plugin loader. There are no C-language dependencies.

## Integration Points
The file rounds out the `plugindir*` family by covering explicit plugin search path injection. It is a driver/plugin-discovery integration test.

## Risks
Changes in path formatting or plugin loader diagnostics can affect the regex match. Because the test uses a fake directory name, it is also inherently a negative-path test.

## Test/Build Signals
The build signal is the pruned inaccessible-plugin diagnostic mentioning `my-plugindir/foo`. No runtime execution occurs.

