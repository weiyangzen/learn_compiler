# Research: sources/cmake/Source/cmObjectLocation.cxx

## Purpose

`cmObjectLocation.cxx` implements tiny path helpers for object-file locations. It provides cheap accessors for the full path, directory portion, basename portion, and per-configuration install-path selection while supporting both long and optional short object-name variants.

## Important APIs and Data Structures

The file implements two small structs declared in the header:

- `cmObjectLocation`, which owns a single `Path` string and provides `Update`, `GetPath`, `GetDirectory`, and `GetName`
- `cmObjectLocations`, which groups `ShortLoc`, `LongLoc`, and per-config `InstallLongLoc` and offers `GetLocation`, `GetPath`, `GetInstallLocation`, and `GetInstallPath`

The use of `cm::string_view` in `GetDirectory` and `GetName` is the important optimization detail: the implementation slices the stored `Path` string without allocating new substrings.

## Control Flow

There is no complex control flow. Each accessor is a small decision tree:

- `GetDirectory` finds the last `'/'` and returns everything before it, or an empty view when no slash exists
- `GetName` returns everything after the last slash, or the whole path if there is no slash
- `GetLocation` and `GetInstallLocation` prefer `ShortLoc` when `UseShortPath::Yes` is requested and a short path exists; otherwise they fall back to `LongLoc`, with `GetInstallLocation` first checking `InstallLongLoc[config]`

This means short-path preference is applied uniformly to both build-tree and install-tree access.

## Dependencies

The implementation depends only on the path-owning structs from the header and the `cm::optional`/`cm::string_view` types used there. There are no filesystem or generator dependencies in this file.

## Integration Points

These helpers are meant to be consumed by target and install-generation code that needs to talk about object-file locations without repeatedly re-splitting strings. The separate install-path lookup suggests integration with generators that may relocate object files during install/export processing while still preferring a short-path form when available.

## Risks

The file assumes object paths use `'/'` separators. That is consistent with CMake's normalized internal paths, but it means callers must not feed unnormalized native Windows backslash paths if they expect directory/name splitting to work. The `string_view` return values also borrow from internal storage, so any caller that stores them past a later `Update` would risk dangling views.

## Test/Build Signals

Tests should verify slash/no-slash behavior, short-path preference, install-path fallback by configuration, and view correctness after path updates. Because the implementation is so small, most failures would show up as wrong object-path strings elsewhere rather than direct runtime diagnostics.
