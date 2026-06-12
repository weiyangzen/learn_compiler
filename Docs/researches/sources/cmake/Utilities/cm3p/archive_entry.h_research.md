# Research: sources/cmake/Utilities/cm3p/archive_entry.h

## Purpose
This wrapper header gives the rest of CMake one stable include path while deferring the actual implementation choice between a system-installed third-party dependency and the vendored copy in `Utilities/`.

## Important APIs/Data Structures
- `#pragma once` is the only guard mechanism; there are no declarations of its own.
- `cmThirdParty.h` is the decision point include; the wrapper relies on it to define feature-selection macros for system-vs-bundled dependency choice.
- The controlling macro is `CMAKE_USE_SYSTEM_LIBARCHIVE`.
- The exported upstream header path is `cmlibarchive/libarchive/archive_entry.h`, with the vendored fallback `cmlibarchive/libarchive/archive_entry.h`.

## Control Flow
- At preprocess time, including this file first brings in `cmThirdParty.h`, then selects either the system header or the vendored header based on `CMAKE_USE_SYSTEM_LIBARCHIVE`.
- The chosen include is marked with `IWYU pragma: export`, signaling that consumers should conceptually depend on the upstream API rather than the wrapper internals.

## Dependencies
- It depends on the selection macro environment established by `cmThirdParty.h` and the build system options behind that file.
- It also depends on the chosen header actually being available at the system or vendored path encoded in this shim.

## Integration Points
- This file is the narrow integration seam that lets the rest of the codebase include a single `cm3p/...` path regardless of how the dependency was configured.
- Its vendored branch points into `cmlibarchive/libarchive/archive_entry.h`, linking this shim directly to the subtree imported by the matching updater script and built by the relevant vendored target.

## Risks
- The wrapper is intentionally thin, so most risk comes from configuration drift: if the macro choice and available headers disagree, the build fails at include time.
- Any rename of the controlling `CMAKE_USE_SYSTEM_*` macro or vendored directory layout must be updated here and in the wider third-party configuration layer.

## Test/Build Signals
- The primary signal is compile-time success for translation units that include this wrapper under both bundled and system-dependency configurations.
- Because the wrapper adds no runtime logic, there are no standalone behavioral tests beyond successful preprocessing/compilation and correct link selection.
