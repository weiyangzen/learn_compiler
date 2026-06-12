# Research: sources/gcc/gcc/config/i386/driver-mingw32.cc

## Purpose
Supplies a tiny host-driver customization for MinGW environments by setting the `_dowildcard` global when `MINGW_DOWILDCARD` is configured.

## Important APIs/Data Structures
- Global `int _dowildcard`
- Preprocessor gate `#ifdef MINGW_DOWILDCARD`

## Control Flow
There is effectively no runtime logic beyond static global initialization. If `MINGW_DOWILDCARD` is defined at build time, `_dowildcard` is emitted with that value so the MinGW runtime chooses whether to perform command-line globbing.

## Dependencies
Depends on MinGW runtime conventions for `_dowildcard` and the build-time macro `MINGW_DOWILDCARD`.

## Integration Points
This file complements the Windows-target driver configuration in `cygming.h` by affecting host runtime argument expansion behavior rather than compiler code generation.

## Risks
Its behavior is environment-specific and subtle: changing `_dowildcard` alters how wildcard arguments reach the driver. Because the file is tiny, the main risk is accidental omission or wrong build-time macro value.

## Test/Build Signals
Validation is mostly behavioral at runtime on MinGW hosts: invoking the driver with wildcard arguments should show the configured globbing policy. Build tests can also verify the symbol is or is not emitted depending on `MINGW_DOWILDCARD`.
