# Research: sources/cmake/Utilities/cmcurl/CMake/PickyWarnings.cmake

## Purpose
This module computes and applies curl's compiler warning policy for C builds. It centralizes baseline warnings, optional "picky" warnings, and warning-as-error behavior, then pushes the resulting flags into both normal target compilation and CMake feature-detection probes.

## Important APIs/data structures
- `_picky`: list of warning and related compiler flags that should be applied to directory compile options.
- `_picky_nocheck`: list of warning flags that should affect real builds but should not be used for compiler feature checks.
- `include(CheckCCompilerFlag)`: enables `check_c_compiler_flag()` for probing optional warning support.
- `set_property(DIRECTORY APPEND PROPERTY COMPILE_OPTIONS ...)`: installs the assembled flags for targets in the current directory.
- `CMAKE_REQUIRED_FLAGS`: extended so `try_compile()` and other detection checks run under the same warning regime.

## Control flow
The file starts by initializing `_picky` and `_picky_nocheck`, then handles `CURL_WERROR` first so warning-as-error behavior is recorded early and adapted to CMake version and compiler family. It adds a small set of unconditional baseline diagnostics, such as `-Werror-implicit-function-declaration` for GNU/Clang and `-W4` for MSVC.

If `PICKY_COMPILER` is enabled, the script branches by compiler family. For GNU and Clang-family compilers it builds large version-gated lists of warning flags, optionally checks support with `check_c_compiler_flag()`, and skips positive warnings that the user explicitly disabled through `CMAKE_C_FLAGS`. For MSVC it installs a curated `-Wall` profile plus many targeted suppressions for known noisy diagnostics.

At the end, clang-cl receives extra rewriting so most warning options are passed via `-clang:` instead of being translated as MSVC flags. The module then logs the chosen warning set, appends it to directory compile options, and appends the check-safe subset to `CMAKE_REQUIRED_FLAGS`.

## Dependencies
- CMake variables: `CURL_WERROR`, `PICKY_COMPILER`, `CMAKE_C_COMPILER_ID`, `CMAKE_C_COMPILER_VERSION`, `CMAKE_C_FLAGS`, `CMAKE_C_STANDARD`, `MSVC`, `MINGW`, `WIN32`, `APPLE`, `DOS`, `CMAKE_GENERATOR`, `CMAKE_VERSION`.
- CMake module `CheckCCompilerFlag`.
- Feature-check machinery elsewhere in the build that consumes `CMAKE_REQUIRED_FLAGS`.

## Integration points
- Included by [sources/cmake/Utilities/cmcurl/CMakeLists.txt](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/CMakeLists.txt:496) after high-level options are declared.
- Its `COMPILE_OPTIONS` updates affect targets created later in the same directory tree, including the in-tree `cmcurl` library and [curltest.c](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/curltest.c:1).
- Its `CMAKE_REQUIRED_FLAGS` changes directly influence the feature checks that `CMakeLists.txt` performs after including this file.

## Risks
- The file encodes a large amount of compiler-version policy, so future compiler releases can introduce warnings that are either unsupported or too noisy, especially around the MSVC upper-version guard and the Clang/AppleClang version tables.
- Because it also changes `CMAKE_REQUIRED_FLAGS`, an overly strict warning set can turn feature detection into false negatives, not just make normal builds noisier.
- The clang-cl rewrite is string-based and assumes most `-W...` options should be tunneled through `-clang:`; unusual flags added later could be misclassified.
- The skip logic only notices `-Wno-...` overrides present in `CMAKE_C_FLAGS`, so suppressions injected through other CMake properties may not prevent re-enabling a warning here.

## Test/build signals
- Emits a status line summarizing the final warning set: `Picky compiler options: ...`.
- Emits a status line when user-provided `CMAKE_C_FLAGS` suppress specific picky warnings.
- Uses `check_c_compiler_flag()` to verify entries in `_picky_detect`, which provides configure-time evidence that a flag is supported before it is enabled.
- The module is active in the embedded `cmcurl` configure path because `CMakeLists.txt` includes it before the in-tree early `return()`.
