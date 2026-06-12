# Research: sources/cmake/Utilities/cmzstd/lib/common/portability_macros.h

## Purpose
`portability_macros.h` is a pure-preprocessor feature-detection layer shared by C and assembly code. It centralizes sanitizer detection, assembly visibility helpers, BMI2 availability, assembly enablement, and CET-related macros without introducing any C symbols.

## Important APIs/data structures
- Compatibility shims: fallback definitions for `__has_attribute`, `__has_builtin`, and `__has_feature`.
- Sanitizer feature macros: `ZSTD_MEMORY_SANITIZER`, `ZSTD_ADDRESS_SANITIZER`, and `ZSTD_DATAFLOW_SANITIZER`.
- Assembly symbol visibility: `ZSTD_HIDE_ASM_FUNCTION(func)`.
- CPU feature macros: `STATIC_BMI2` and `DYNAMIC_BMI2`.
- Assembly gating macros: `ZSTD_ASM_SUPPORTED` and `ZSTD_ENABLE_ASM_X86_64_BMI2`.
- CET integration macro: `ZSTD_CET_ENDBRANCH`.

## Control flow
- The header works entirely through conditional preprocessing.
- It first normalizes `__has_*` support so later feature tests compile on non-Clang compilers.
- Sanitizer macros are then derived from compiler features or predefined instrumentation macros.
- BMI2 support is split into:
  - `STATIC_BMI2`, when the compiler target already includes BMI2.
  - `DYNAMIC_BMI2`, when the compiler can emit target-attributed functions on x86 but BMI2 is not globally enabled.
- Assembly support is enabled only for GNU-compatible compilers on Linux/macOS/Windows, and disabled under MSAN or DFSAN because those sanitizers require full instrumentation.
- `ZSTD_ENABLE_ASM_X86_64_BMI2` is computed from explicit non-disablement, assembly support, x86-64 target selection, and either dynamic or static BMI2 support.
- CET support conditionally includes `<cet.h>` on ELF x86 targets and derives the branch-protection marker if available; otherwise it falls back to an empty macro.

## Dependencies
- The header intentionally avoids C code and only depends on compiler predefined macros and, optionally, `<cet.h>` via `__has_include`.

## Integration points
- `fse_decompress.c` uses `DYNAMIC_BMI2` to compile optional BMI2-specialized decode bodies.
- HUF and other entropy/assembly-enabled code can use the assembly gating macros to decide whether to compile assembly implementations.
- Shared C/ASM consumers rely on the guarantee that this header contains only macros and is therefore safe in both preprocessing contexts.

## Risks
- Because this file controls compile-time feature selection globally, a mistaken macro condition can silently disable optimized code or enable code paths unsupported by a platform/toolchain combination.
- The Windows BMI2 heuristic treats AVX2 support under MSVC as sufficient for BMI2; that assumption is encoded policy and should remain validated against the supported compiler set.
- Any accidental addition of C declarations would break the documented “macros only” contract for assembly consumers.

## Test/build signals
- The file’s value is primarily in matrix coverage: GCC vs Clang vs MSVC, x86 vs non-x86, sanitizer-enabled builds, and assembly-disabled builds.
- The conditional inclusion of `<cet.h>` and derivation of `ZSTD_CET_ENDBRANCH` are concrete build-time probes worth validating on ELF x86 targets.
- The header defines no runtime tests itself, so successful compilation under diverse configurations is the key signal.
