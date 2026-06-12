# Research: sources/cmake/Modules/WriteCompilerDetectionHeader.cmake

## Purpose
Generates a preprocessor header describing compiler identity, compiler version, and selected compile-feature support, plus compatibility macros that map newer language constructs onto older compilers when possible.

## Important APIs/Data Structures
- Policy gate `CMP0120` controls whether the module is still available.
- Includes `CMakeCompilerIdDetection.cmake`.
- Internal helpers: `_load_compiler_variables`, `_simpledefine`, `_simplebaredefine`, `_check_feature_lists`.
- Public API: `write_compiler_detection_header(FILE ... PREFIX ... COMPILERS ... FEATURES ... [BARE_FEATURES ...])`.
- Generated macro families:
  `<PREFIX>_COMPILER_IS_<Compiler>`,
  `<PREFIX>_COMPILER_VERSION_*`,
  `<PREFIX>_COMPILER_<FEATURE>`,
  symbol/compatibility macros like `<PREFIX>_CONSTEXPR`, `<PREFIX>_NOEXCEPT`, `<PREFIX>_DEPRECATED`, `<PREFIX>_STATIC_ASSERT`.

## Control Flow
- On include, it errors if `CMP0120` is `NEW`, warns if unset, then loads compiler-ID helpers.
- `write_compiler_detection_header` validates mandatory `FILE`, `PREFIX`, compiler list, and feature list, checks version compatibility, and validates split-output settings.
- It normalizes feature requests into C and CXX feature lists and ensures the requested compilers are among the supported set.
- For each active language, it loads compiler-specific feature/version metadata from `${CMAKE_ROOT}/Modules/Compiler/*-FeatureTests.cmake` and `*-DetermineCompiler.cmake`.
- It emits compiler-ID detection code, then per-compiler feature macros, optionally splitting compiler-specific bodies into separate support headers.
- After feature booleans, it appends higher-level compatibility macros for specific constructs such as `alignas`, `alignof`, `nullptr`, `thread_local`, `static_assert`, and deprecation attributes.
- If `BARE_FEATURES` is requested, it also defines raw language tokens like `final` or `noexcept` when unsupported.
- Finally it appends optional prolog/epilog text and writes the main header plus optional compiler-specific headers.

## Dependencies
- Depends on the compiler metadata shipped under `${CMAKE_ROOT}/Modules/Compiler/`.
- Uses global known-feature properties `CMAKE_C_KNOWN_FEATURES` and `CMAKE_CXX_KNOWN_FEATURES`.
- Uses `file(CONFIGURE)` rather than `configure_file` so all content is synthesized in-memory.

## Integration Points
- Intended for projects that want a generated portable feature header without making every feature a hard requirement.
- Can emit auxiliary support files for installation alongside the main header.
- Bridges compile-feature metadata from CMake internals into plain C/C++ preprocessor macros consumed directly in source code.

## Risks
- Entire module is deprecated/removed behind policy, so its long-term viability is poor.
- Feature handling is compiler-identifier based and only covers a fixed supported compiler set.
- The generated fallback macros are sophisticated and can become difficult to debug when interacting with project-defined macros or unusual compiler modes.
- Using `BARE_FEATURES` to define tokens like `final` or `nullptr` can create namespace or keyword-substitution surprises.

## Test/Build Signals
- Numerous `FATAL_ERROR`s guard invalid argument combinations, unsupported compilers, unsupported features, bad version compatibility, and invalid output layout.
- Successful execution materializes the main generated header and, if requested, compiler-specific support headers returned in `OUTPUT_FILES_VAR`.
