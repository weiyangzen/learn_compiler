# Research: sources/cmake/Utilities/cmzstd/lib/common/debug.c

## Purpose

`debug.c` exists solely to define the process-global debug verbosity variable used by Zstandard's logging macros when runtime debug tracing is enabled.

## Important APIs and Data Structures

The only symbol of note is `int g_debuglevel`, initialized from the compile-time `DEBUGLEVEL` macro declared in `debug.h`.

## Control Flow

There is effectively no runtime control flow. The file includes `debug.h` and conditionally emits the global variable unless it is building for the Linux kernel with debug tracing disabled, where an empty translation unit would otherwise trigger pedantic warnings.

## Dependencies

It depends entirely on `debug.h` and the macros that header defines, including `DEBUGLEVEL` and `ZSTD_LINUX_KERNEL`.

## Integration Points

`RAWLOG()` and `DEBUGLOG()` in `debug.h` reference `g_debuglevel` when `DEBUGLEVEL >= 2`, making this file the single storage definition that backs dynamic trace filtering across the process.

## Risks

The design is intentionally simple but not thread-protected, so changing `g_debuglevel` concurrently is racy by design. The file also exists partly to satisfy build-system constraints about empty translation units, so removing it or "simplifying" it can reintroduce portability warnings.

## Test/Build Signals

Signals are mainly build-oriented: successful linkage with exactly one definition of `g_debuglevel`, and observable runtime trace gating when building with `DEBUGLEVEL >= 2` and mutating the variable during tests or manual debugging.
