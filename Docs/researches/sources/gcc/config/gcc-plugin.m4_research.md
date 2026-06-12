# Research: sources/gcc/config/gcc-plugin.m4

## Purpose
`gcc-plugin.m4` gates GCC host-side plugin support. It decides whether plugins can be enabled at all, computes extra link flags in `pluginlibs`, and discovers LTO plugin arguments for `ar` and target tools.

## Important APIs/Data Structures
The primary macros are `GCC_ENABLE_PLUGINS`, `GCC_PLUGIN_OPTION`, and `GCC_PLUGIN_OPTION_FOR_TARGET`. Key shell variables are `enable_plugin`, `default_plugin`, `plugin_check`, `pluginlibs`, `plugin_rdynamic`, and `plugin_option`, with `gcc_target_cv_working` caching whether the target compiler can compile simple code.

## Control Flow
`GCC_ENABLE_PLUGINS` parses `--enable-plugin`, applies host-specific defaults for MinGW, Darwin, and generic ELF-like hosts, then tests exported symbols, optional `-rdynamic`, `dlopen` availability, and whether `-fPIC -shared` can produce a shared object. On failure it clears `pluginlibs` and may disable plugins or raise `AC_MSG_ERROR` if plugins were explicitly requested. `GCC_PLUGIN_OPTION` then looks for `liblto_plugin` variants via `--print-prog-name` or `--print-file-name`, validates `ar --plugin ... rc`, and returns the usable argument. `GCC_PLUGIN_OPTION_FOR_TARGET` repeats LTO plugin discovery through `CC_FOR_TARGET` after confirming the target compiler is operational.

## Dependencies
The file relies on compiler, linker, and binutils behavior rather than only m4 expansion. It uses `AC_CHECK_TOOL`, `AC_SEARCH_LIBS`, `AC_TRY_LINK`, `AC_TRY_COMPILE`, host/build/target triplets, `nm`/`objdump`, and `ar`.

## Integration Points
This macro family feeds top-level GCC configuration for plugin-capable builds and binutils interoperability. `pluginlibs` is consumed by make logic building plugin-aware binaries, while returned `--plugin <path>` fragments integrate into archive tool invocation for LTO-enabled objects.

## Risks
The checks are host-policy heavy and can be brittle on unusual toolchains. Symbol-export probing writes temporary test files manually, `-rdynamic` and `-shared` semantics differ across platforms, and partial success can still miss runtime loader problems. Cross situations where host and target tools diverge are especially sensitive.

## Test/Build Signals
Expected configure output includes checks for exported symbols, `-rdynamic`, `dlopen`, `-fPIC -shared`, and target `-plugin` support. Hard failures show explicit plugin capability errors; soft failures appear as `enable_plugin=no`, empty `pluginlibs`, or `no` for `plugin_option`.
