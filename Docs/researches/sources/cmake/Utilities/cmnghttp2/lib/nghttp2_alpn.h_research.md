# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_alpn.h

## Purpose

`nghttp2_alpn.h` is a thin internal-facing include wrapper for the ALPN helper implementation. Its role is to centralize configuration-header inclusion and then expose the public nghttp2 declarations needed by `nghttp2_alpn.c`.

## Important APIs/Data Structures

- The header itself declares no functions, structs, or macros beyond the include guard.
- `HAVE_CONFIG_H` gates optional inclusion of `config.h`, allowing build-system generated configuration to affect compilation.
- The real API surface comes from `<nghttp2/nghttp2.h>`, which contributes the exported ALPN function declarations and protocol constants used by the `.c` file.

## Control Flow

- There is no runtime control flow in this header.
- At compile time, the flow is:
- If `HAVE_CONFIG_H` is defined, include `config.h`.
- Always include `<nghttp2/nghttp2.h>`.
- Because the header has no local declarations, it mainly standardizes include order for the implementation file.

## Dependencies

- Optional dependency on generated `config.h`.
- Mandatory dependency on the public header `<nghttp2/nghttp2.h>`.
- Its main known consumer in this subset is `sources/cmake/Utilities/cmnghttp2/lib/nghttp2_alpn.c`.

## Integration Points

- Internal nghttp2 source files can include this wrapper to pick up build configuration and the public ALPN-related declarations in one step.
- The `HAVE_CONFIG_H` pattern indicates integration with autotools/CMake-style generated configuration headers.
- Because the file contains no standalone declarations, its integration value is mostly organizational and build-system oriented.

## Risks

- The header is simple, but correctness depends on build configuration consistency: if `HAVE_CONFIG_H` is set incorrectly, compilation may fail or configuration-dependent behavior may diverge.
- Since it re-exports a broad public header rather than a minimal local declaration set, changes in `nghttp2.h` can affect this compilation unit even when ALPN logic itself is unchanged.
- The file does not isolate implementation-only declarations, so there is limited encapsulation benefit beyond include ordering.

## Test/Build Signals

- The conditional `config.h` include is a clear build-system signal that this source tree supports generated compile-time feature configuration.
- The absence of local declarations indicates this header exists mainly to normalize build inputs for `nghttp2_alpn.c`.
- No tests or build commands were run for this task; the report is based on the include structure visible in this header and the way the paired `.c` file uses it.
