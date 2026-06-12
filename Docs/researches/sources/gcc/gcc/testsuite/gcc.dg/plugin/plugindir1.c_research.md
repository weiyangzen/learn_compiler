# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/plugindir1.c

## Purpose
This test verifies GCC’s short plugin-name expansion for `-fplugin=foo` during compilation. It specifically checks the error path when the plugin file cannot be found via the default plugin search directory.

## Important APIs/Data Structures
There is no code body. The important interface is the command-line option `-fplugin=foo` and the expected diagnostic mentioning an inaccessible plugin file expanded from the short name.

## Control Flow
The compiler attempts to resolve `foo` to a shared object in the default plugin directory while compiling with `-c`. The testsuite prunes the expected inaccessible-file diagnostic rather than asserting exact platform-specific library suffixes.

## Dependencies
The file depends on GCC plugin loader behavior and host shared-library naming (`.so` or `.dylib`). There are no source-level dependencies.

## Integration Points
This is a loader/driver test rather than a semantic compilation test. It lives in the plugin tests directory because it validates command-line plugin discovery rules.

## Risks
The test is platform-sensitive due to differing plugin suffixes and diagnostic wording, which is why it uses `dg-prune-output`. Changes to plugin search logic or message wording can still affect it.

## Test/Build Signals
Expected signal is the inaccessible plugin diagnostic being pruned from output while the compile action otherwise behaves as a negative test. There is no runtime execution.

