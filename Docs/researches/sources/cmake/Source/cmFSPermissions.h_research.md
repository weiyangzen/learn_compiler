# Research: sources/cmake/Source/cmFSPermissions.h

## Purpose
Declares platform-normalized permission-bit constants and the helper that maps permission keywords onto a `mode_t` bitmask.

## Important APIs/Data Structures
- Defines `mode_owner_*`, `mode_group_*`, `mode_world_*`, `mode_setuid`, and `mode_setgid`.
- Uses Windows-specific constants under `_WIN32 && !__CYGWIN__`, and POSIX `S_I*`/`S_IS*` constants otherwise.
- Declares `bool stringToModeT(std::string const& arg, mode_t& permissions);`.

## Control Flow
There is no runtime logic in the header beyond platform-specific constant selection. It standardizes symbolic permission bits so callers and the implementation can use one namespace regardless of host platform.

## Dependencies
- `cm_sys_stat.h` for `mode_t` and permission macros.
- Standard string support.

## Integration Points
This header is the abstraction layer between higher-level permission-parsing code and the differing platform definitions of file mode bits.

## Risks
- Windows mappings use numeric literals for group/world/setuid/setgid compatibility rather than native Windows semantics, so behavior is necessarily approximate.
- Any caller that assumes POSIX-only bits exist uniformly would need to respect these normalized aliases instead of raw `S_I*` macros.

## Test/Build Signals
Cross-platform compilation is the main signal. Unit tests should verify that token parsing produces the expected combined mask on both Windows and POSIX builds.
