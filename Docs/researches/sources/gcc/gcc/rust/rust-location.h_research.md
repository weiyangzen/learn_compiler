# Research: sources/gcc/gcc/rust/rust-location.h

## Purpose
Provides the Rust frontend's GCC-specific location glue by importing `rich-location` support and defining `UNDEF_LOCATION` as the frontend's canonical "unknown location" sentinel.

## Important APIs/data structures
- Includes `rich-location.h` and `rust-system.h`.
- Macro `UNDEF_LOCATION` mapped to `UNKNOWN_LOCATION`.

## Control flow
This file has no runtime control flow. It exists to standardize location-type inclusion and the undefined-location macro across the frontend.

## Dependencies
- Depends on GCC location infrastructure through `rich-location.h`.
- Included by multiple frontend files such as diagnostics, linemap, and backend wrappers.

## Integration points
- `UNDEF_LOCATION` is used throughout the frontend wherever a diagnostic or synthesized AST item lacks a meaningful source position.
- Serves as part of the base include set for backend and diagnostic APIs.

## Risks
- Minimal file, but it centralizes a sentinel used widely; changing the macro would have broad frontend effects.

## Test/build signals
- No tests or selfchecks are present.
- Build correctness is implicit: if GCC location headers change incompatibly, many frontend files would fail to compile.
