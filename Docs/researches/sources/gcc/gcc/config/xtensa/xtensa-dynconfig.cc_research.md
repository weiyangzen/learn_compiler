# Research: sources/gcc/gcc/config/xtensa/xtensa-dynconfig.cc

## Purpose
This file implements runtime loading of Xtensa configuration descriptors from an optional plugin specified by the `XTENSA_GNU_CONFIG` environment variable. It provides a fallback to built-in configuration objects when no plugin is present or when a symbol-specific default is allowed.

## Important APIs/data structures
- `xtensa_load_config(...)`: core loader and symbol resolver.
- Accessors `xtensa_get_config_v1()` through `xtensa_get_config_v4()` and `xtensa_get_config_strings()`.
- Platform shims for `dlopen`, `dlsym`, `dlclose`, and `dlerror` on Windows.
- `XTENSA_CONFIG_INSTANCE_LIST` and `XTENSA_CONFIG_ENTRY_LIST`: macro-generated built-in config instances and metadata strings.

## Control flow
On first use, `xtensa_load_config` checks `XTENSA_GNU_CONFIG`. If plugin support is enabled and the variable is set, it loads the shared object, verifies `plugin_is_GPL_compatible`, and caches the handle. Later calls resolve the requested symbol name; if absent and a per-symbol default was supplied, that default is returned, otherwise GCC emits a fatal error. Without plugin support, defining the environment variable is itself a fatal error. Each public accessor lazily caches the resolved config pointer.

## Dependencies
The file depends on `xtensa-config.h`, `xtensa-dynconfig.h`, GCC diagnostics, and either POSIX `dlfcn.h` or Win32 `LoadLibrary`/`GetProcAddress`. It also uses GCC’s plugin licensing convention by checking for `plugin_is_GPL_compatible`.

## Integration points
The common Xtensa backend uses these accessors to consume hardware/configuration facts without hardwiring them at compile time. The string accessor also exposes a diagnostic/introspection view of the active configuration.

## Risks
Dynamic loading introduces environment sensitivity, plugin ABI expectations, and licensing checks that fail at compiler startup rather than build time. The cached-handle design assumes a single process-wide Xtensa configuration. Symbol defaults vary by config version, so missing plugin symbols can silently fall back for some versions but not others.

## Test/build signals
Useful signals include unit-style tests with and without `XTENSA_GNU_CONFIG`, plugin load-failure tests, and symbol-missing tests for both hard-fail and defaulted cases. Cross-platform build success on POSIX and Windows shims is also relevant.
