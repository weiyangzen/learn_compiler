# Research: sources/cmake/Source/cmObjectLocation.h

## Purpose

`cmObjectLocation.h` declares small value types for storing and selecting object-file paths. It provides a normalized way for the rest of CMake to carry both a canonical long path and an optional short-object-name path, plus optional install-time variants keyed by configuration.

## Important APIs and Data Structures

`cmObjectLocation` is a simple mutable wrapper around one `std::string Path`. Its API exposes:

- `Update`
- `GetPath`
- `GetDirectory`
- `GetName`

`cmObjectLocations` is the higher-level selector. It contains:

- `ShortLoc`: optional short object location
- `LongLoc`: required primary object location
- `InstallLongLoc`: per-config install-location overrides

The nested `UseShortPath` enum makes the short-path selection explicit at call sites.

## Control Flow

The declaration reveals a consistent selection policy:

1. callers choose `UseShortPath::Yes` or `No`
2. `GetLocation`/`GetInstallLocation` decide whether a short path is available
3. if not, they fall back to the long build/install path

This design avoids exposing the optional/override logic repeatedly at each call site.

## Dependencies

The header depends only on standard containers, `cm::optional`, and `cm::string_view`, keeping it lightweight and easy to include from path-heavy generation code.

## Integration Points

These structs are likely used by target generators and installers that need to compute or cache object-file names in multiple forms. The presence of install-specific data indicates the abstraction is meant to survive past pure compilation into packaging/export workflows.

## Risks

The main risk is semantic rather than algorithmic: callers must understand that `InstallLongLoc` only stores long install-path overrides, while short-path selection is still driven by `ShortLoc`. The `string_view` accessors also imply lifetime constraints on returned directory/name slices.

## Test/Build Signals

Coverage should ensure that short-path selection, install-path override selection, and directory/name extraction all behave consistently. Since this is a low-level carrier type, regressions are more likely to surface in object-name collisions or wrong install metadata than in isolated runtime failures.
