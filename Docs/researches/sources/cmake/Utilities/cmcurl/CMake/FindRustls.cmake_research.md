# Research: sources/cmake/Utilities/cmcurl/CMake/FindRustls.cmake

## Purpose
This module locates the Rustls C API library and augments it with required platform libraries before exporting `CURL::rustls`.

## Important APIs/Data Structures
Inputs are `RUSTLS_INCLUDE_DIR` and `RUSTLS_LIBRARY`. Outputs are `RUSTLS_FOUND`, `RUSTLS_VERSION`, `_rustls_*` variables, and imported target `CURL::rustls`. Platform-specific extra libraries include Apple `Security` and `Foundation`, or on non-Windows non-Apple systems `pthread`, `dl`, and `m`.

## Control Flow
The script tries pkg-config first and otherwise falls back to manual `find_path`/`find_library`. If Rustls is found, it conditionally discovers and appends required platform frameworks or libraries before constructing the imported target. On Apple, missing frameworks are treated as fatal configuration errors.

## Dependencies
It depends on `PkgConfig`, `FindPackageHandleStandardArgs`, the Rustls development package, and platform frameworks or system libraries required by Rustls.

## Integration Points
The resulting `CURL::rustls` target gives cmcurl a ready-to-link Rustls backend with its ancillary platform dependencies already modeled. This keeps TLS-backend selection logic elsewhere simpler.

## Risks
Platform-specific link augmentation is essential here; bypassing the imported target would likely miss required frameworks or libraries. The module does not extract a version in manual mode, so compatibility checks depend on pkg-config or external policy.

## Test/Build Signals
Success is visible at configure time through `RUSTLS_FOUND` and the created target. Apple failures are intentionally explicit because missing frameworks would otherwise surface later as link errors.
