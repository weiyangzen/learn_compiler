# Research: sources/gcc/config/clang-plugin.m4

## Purpose
`clang-plugin.m4` detects the LLVM gold plugin file when GCC is being configured with Clang-based tooling.

## Important APIs/data structures
It defines `CLANG_PLUGIN_FILE` and `CLANG_PLUGIN_FILE_FOR_TARGET`. Important variables are `clang_cv_is_clang`, `clang_target_cv_working`, `LLVM_CONFIG`, `LLVM_CONFIG_FOR_TARGET`, `plugin_names`, `plugin_file`, `AR`, and the caller variable supplied as `$1`.

## Control flow
The host macro preprocesses for `__clang__`, looks up `llvm-config`, and tries to locate `LLVMgold.so` either through `${CC} --print-file-name` or `llvm-config --libdir`. If it finds a candidate, it sanity-checks `ar --plugin <plugin>` by creating a trivial archive. The target macro temporarily switches `CC` to `CC_FOR_TARGET`, verifies the target compiler is Clang, finds target `llvm-config`, and resolves the same plugin file without the archive sanity test.

## Dependencies
It depends on Autoconf compile/preprocess probes, Clang, `llvm-config`, and an archive tool that supports the plugin option.

## Integration points
Configure scripts can use the located plugin path when enabling LTO or Clang plugin flows for host or target tools.

## Risks
The file only searches `LLVMgold.so`, so alternate plugin names or layouts are not handled. A plugin may exist but still be unusable with the selected `ar` or linker version.

## Test/build signals
Signals are configure messages about finding Clang and the plugin file, successful `ar --plugin ... rc` execution, and downstream LTO/archive operations succeeding with the chosen plugin path.
