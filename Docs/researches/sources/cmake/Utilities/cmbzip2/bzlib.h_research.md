# Research: sources/cmake/Utilities/cmbzip2/bzlib.h

## Purpose
This is the public libbzip2 header. It defines the exported status/action constants, the `bz_stream` structure, the `BZFILE` abstraction for stdio wrappers, and the complete API surface that external code is expected to call.

## Important APIs/Data Structures
`bz_stream` is the main shared data structure. It carries input/output pointers and byte counts, 64-bit totals split into high/low 32-bit halves, an opaque internal `state`, and caller-provided allocation hooks `bzalloc` / `bzfree`. The API is split into low-level streaming functions (`BZ2_bzCompress*`, `BZ2_bzDecompress*`), stdio-style wrappers (`BZ2_bzRead*`, `BZ2_bzWrite*`), buffer-to-buffer helpers, and zlib-compatibility functions such as `BZ2_bzopen` and `BZ2_bzread`.

## Control Flow
As a header, this file does not implement algorithms, but it establishes the lifecycle the implementation follows: initialize a stream, repeatedly call compress or decompress until the returned status changes, and then call the corresponding `End` function. The higher-level `BZFILE` functions define a second control path where the library owns an internal `bz_stream` and the caller interacts through file-oriented reads and writes instead.

## Dependencies
The header conditionally includes `<stdio.h>` unless `BZ_NO_STDIO` is set. On Windows it includes `<windows.h>` and adjusts `BZ_API` / `BZ_EXTERN` to handle import/export and `WINAPI` calling conventions.

## Integration Points
Everything outside the private bzip2 sources integrates through this file. `dlltest.c` depends on the `BZ_IMPORT` and exported function declarations. `unzcrash.c` uses the buffer helpers. Any external project embedding this bundled library will compile against the contracts declared here.

## Risks
The API requires callers to manage mode sequencing correctly, including `BZ_RUN`, `BZ_FLUSH`, and `BZ_FINISH`. The total byte counters are manually split into low/high halves, so consumers must combine them themselves for 64-bit accounting. `BZ_NO_STDIO` and Windows import/export macros change the visible API surface, so build configuration can silently remove functions or alter symbol linkage expectations.

## Test/Build Signals
The header exposes many negative status codes, suggesting callers are expected to branch carefully on exact outcomes. The presence of both stdio and non-stdio modes, plus the compatibility API marked as unofficial in comments, is a build-time signal that different embedders may rely on different subsets of the interface.
