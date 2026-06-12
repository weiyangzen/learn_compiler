# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_debug.c

## Purpose
This file implements the nghttp2 internal debug print hook. In debug builds it routes formatted trace output through a configurable callback, and in non-debug builds it compiles that customization entry point into a no-op.

## Important APIs/Data Structures
- `nghttp2_default_debug_vfprintf_callback`: default sink that writes formatted output to `stderr` with `vfprintf`.
- `static_debug_vprintf_callback`: process-wide function pointer initialized to the default sink in `DEBUGBUILD`.
- `nghttp2_debug_vprintf`: variadic wrapper that checks whether a callback is installed, then forwards `va_list` arguments.
- `nghttp2_set_debug_vprintf_callback`: setter for the callback in debug builds, and a no-op stub otherwise.

## Control Flow
Under `#ifdef DEBUGBUILD`, callers invoke `nghttp2_debug_vprintf`, which creates a `va_list` and forwards it to the currently installed callback if non-null. The setter simply swaps the static global pointer. Under non-debug builds, only the setter symbol remains and discards its argument, meaning any `DEBUGF` macro expansion from the header is compiled away.

## Dependencies
- `nghttp2_debug.h` for the callback typedef and public declarations.
- `<stdio.h>` for `stderr` and `vfprintf`.
- Variadic support is pulled transitively via the public nghttp2 headers included by `nghttp2_debug.h`.

## Integration Points
- `nghttp2_hd.c` and `nghttp2_frame.c` call `DEBUGF(...)` extensively around encode/decode and framing transitions.
- Applications embedding the library can install a custom debug sink in debug builds to capture traces.

## Risks
- The callback pointer is global and unsynchronized, so concurrent replacement from multiple threads would race.
- Debug output includes header names and values in `nghttp2_hd.c`, which is useful diagnostically but may expose sensitive material in debug logs.
- Non-debug builds silently ignore callback installation, so tooling that expects runtime debug capture must ensure `DEBUGBUILD` is enabled.

## Test/Build Signals
- Build-time behavior is bifurcated entirely by `DEBUGBUILD`, so both configurations matter for coverage.
- The code is small; meaningful validation comes from observing trace-producing modules under debug builds rather than isolated unit tests.
