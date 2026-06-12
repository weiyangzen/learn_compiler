# Research: sources/cmake/Utilities/cmzstd/lib/common/cpu.h

## Purpose

`cpu.h` provides a compact x86 CPUID probing layer for Zstandard. It captures selected feature-register values and exposes per-feature query helpers used by runtime dispatch or feature detection code.

## Important APIs and Data Structures

The main data structure is `ZSTD_cpuid_t`, which stores `f1c`, `f1d`, `f7b`, and `f7c` feature registers. `ZSTD_cpuid()` populates that structure. Macro-generated helpers such as `ZSTD_cpuid_sse2()`, `ZSTD_cpuid_avx2()`, `ZSTD_cpuid_bmi2()`, `ZSTD_cpuid_aes()`, and many others test individual bits.

## Control Flow

`ZSTD_cpuid()` selects among several architecture/compiler-specific implementations. It uses MSVC intrinsics on supported Windows x86/x64 builds, includes inline-assembly workarounds for known Clang and PIC-register issues, falls back to generic inline assembly on x86/x86_64 GCC-style environments, and otherwise leaves all feature registers zeroed. The feature helper functions are then mechanically derived from the stored register bits.

## Dependencies

The file includes `mem.h` for integer typedefs and conditionally includes `<intrin.h>` on MSVC. It depends on compiler/architecture macros to choose the correct CPUID sequence.

## Integration Points

This header supports runtime CPU feature detection inside Zstandard's portable common layer. Even though the vendored build disables `DYNAMIC_BMI2` in `CMakeLists.txt`, this file still defines the general mechanism other configurations can use for feature-gated code paths.

## Risks

Inline assembly and reserved-register handling are the main risk areas. The file already contains special handling for Clang's historical `rbx` preservation bug and for 32-bit PIC `ebx` constraints, which shows how easy it is to get wrong. On non-x86 targets the zeroed-result behavior must also be acceptable to callers.

## Test/Build Signals

Good signals include successful compilation on MSVC, GCC, and Clang x86 targets, runtime checks that reported features match the host CPU, and basic non-x86 builds verifying that the fallback path compiles cleanly and safely returns no features rather than failing.
