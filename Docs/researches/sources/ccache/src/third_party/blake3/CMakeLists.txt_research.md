# Research: sources/ccache/src/third_party/blake3/CMakeLists.txt
## Purpose
This CMake file defines how the bundled BLAKE3 library is built, including portable sources, optional SIMD/assembly accelerators, and dependency registration metadata.

## Important APIs/Data Structures
Key build constructs are `register_dependency(Blake3 BUNDLED 1.8.2)`, the `dep_blake3` static library target, and the helper function `_add_blake3_source_if_enabled(feature, msvc_flags, others_flags, intrinsic)`.

## Control Flow
The script starts with portable sources, then probes per-feature assembly or intrinsic support for SSE2, SSE4.1, AVX2, AVX512, and NEON. For each feature it first prefers an assembly implementation when possible, falls back to a C intrinsic implementation if compilation succeeds, and otherwise defines `BLAKE3_NO_<FEATURE>` on the target. There is also generator- and toolchain-specific handling for MSVC/MASM quirks.

## Dependencies
It depends on CMake feature-check modules like `CheckCSourceCompiles`, source files under `blake3/`, the local `register_dependency` macro from the larger build, and target `standard_settings`.

## Integration Points
This build script determines which optimized BLAKE3 translation units, including `blake3_avx2.c`, are compiled into `dep_blake3`, which downstream ccache code can then link against.

## Risks
SIMD feature detection is configuration-sensitive and can vary by compiler, generator, and architecture. Incorrect probing could silently disable optimizations or select incompatible assembly.

## Test/Build Signals
The CMake configure log is a primary signal because it reports per-feature probe success/failure. Multi-platform build coverage matters here more than runtime logic coverage.
