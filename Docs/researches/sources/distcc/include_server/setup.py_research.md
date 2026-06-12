# Research: sources/distcc/include_server/setup.py

## Purpose
Builds the `include_server` Python package and its `distcc_pump_c_extensions` native extension for distcc pump mode.

## Important APIs/Data Structures
- `GetIncludes(flags)`: shell-splits `CPPFLAGS`, rejects `-Iquote`, `-Isystem`, and `-I-`, and returns normalized `-I` directories.
- `setuptools.Extension(...)`: declares the C extension source list, include directories, and `_GNU_SOURCE` macro.
- `args`: setup metadata including `package_dir`, `version`, `packages`, and `ext_modules`.

## Control Flow
The script reads `CPPFLAGS` and `SRCDIR` from the environment, parses include paths, absolutizes `SRCDIR`, constructs the extension, runs `doctest.testmod()` for `GetIncludes`, and finally calls `setuptools.setup(**args)`.

## Dependencies
Uses `setuptools`, `doctest`, `os`, `shlex`, and `sys`. It also depends on the distcc C sources and `include_server/c_extensions/distcc_pump_c_extensions_module.c` being present under `SRCDIR`.

## Integration Points
It is the build bridge between the Python include server package and the distcc C implementation, pulling compiler include directories from the build environment instead of hardcoding them.

## Risks
Build correctness depends on environment variables being set exactly as expected. `GetIncludes` is intentionally partial, so unusual compiler flag patterns may be ignored or rejected. Missing or relative `SRCDIR` values can fail the build or place outputs incorrectly.

## Test/Build Signals
Inline doctests validate the flag parser on every invocation. Successful setup also implies the listed C sources and resolved include directories are usable by the extension build.
