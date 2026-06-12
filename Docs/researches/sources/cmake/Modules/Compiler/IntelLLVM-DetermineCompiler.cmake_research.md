# Research: sources/cmake/Modules/Compiler/IntelLLVM-DetermineCompiler.cmake

## Purpose
- Defines compiler-identification probe fragments that CMake injects into its compiler-ID test source for this toolchain family.
- Anchors detection on a preprocessor predicate stored in `_compiler_id_pp_test`.
- Maps vendor macros into normalized `@PREFIX@COMPILER_VERSION_*` fields so later detection code can record a usable version tuple.

## Important APIs/Data Structures
- Primary data variables include `_compiler_id_pp_test`, `_compiler_id_version_compute`, `_compiler_id_simulate`.

## Control Flow
- CMake reads this file while configuring compiler identification, then splices the stored macro text into a generated probe translation unit.
- The file itself is mostly straight-line assignments; the meaningful branching happens later inside the generated preprocessor code.

## Dependencies
- Depends on CMake’s compiler-ID framework to consume `_compiler_id_pp_test`, `_compiler_id_version_compute`, and any `_compiler_id_simulate` fragments.

## Integration Points
- Feeds vendor detection results into the broader language-specific compiler selection logic under `CMakeDetermine*Compiler.cmake` and related platform modules.
- Also advertises simulator compatibility through `@PREFIX@SIMULATE_ID`/`@PREFIX@SIMULATE_VERSION_*` so CMake can layer GNU/MSVC-style behavior on top of vendor frontends.

## Risks
- If the vendor changes predefined macro formats, CMake may mis-detect the compiler version or the simulated frontend and pick the wrong flag tables.
- These files are brittle because they encode exact macro arithmetic and one-off exceptions for beta or legacy releases.

## Test/Build Signals
- There are no standalone tests or build rules here; the only signal is whether compiler identification succeeds during configure.
- Any failure typically surfaces as a wrong `CMAKE_<LANG>_COMPILER_ID`/version or an inability to match downstream compiler modules.
