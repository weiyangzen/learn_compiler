# Research: sources/cmake/Modules/CMakeCompilerIdDetection.cmake

## Purpose
This module synthesizes the preprocessor-driven compiler-identification source content used by CMake's compiler-id probes. It aggregates compiler-specific detection fragments and emits ordered `#if/#elif` blocks that define compiler id and version extraction macros.

## Important APIs/Data Structures
- `_readFile(file)`: includes a compiler fragment and exports `_compiler_id_*` snippets keyed by compiler name.
- `compiler_id_detection(outvar lang ...)`: main generator function.
- Collects fragments from `Modules/Compiler/*-DetermineCompiler.cmake`, excluding the sibling language when appropriate (`C` vs `CXX`).
- Supports options `ID_STRING`, `VERSION_STRINGS`, `ID_DEFINE`, `PLATFORM_DEFAULT_COMPILER`, and `PREFIX`.
- Produces `CMAKE_<lang>_COMPILER_ID_CONTENT`.

## Control Flow
- For most languages except Fortran, CSharp, and ISPC, it globs compiler detection fragments and filters cross-language overlaps.
- It loads all fragments, defines an explicit compiler ordering, then emits per-compiler detection blocks in that order.
- Ordering is deliberate so impersonating compilers like Intel or Clang are detected before GNU/MSVC.
- CUDA and HIP override the ordered set to just `NVIDIA` and `Clang`.

## Dependencies
- Includes dynamically discovered files under `Modules/Compiler/`.
- Uses `cmake_parse_arguments` and `string(CONFIGURE)` to build the generated source text.

## Integration Points
- Feeds the source content consumed by `CMakeDetermineCompilerId.cmake` and the various language-specific determine modules.
- Exposes optional `CID_PREFIX` behavior so generated macros can be namespaced.

## Risks
- Correct detection depends heavily on the manual ordering list.
- Missing `_compiler_id_pp_test_*` content for any listed compiler causes a fatal error.
- Globbing compiler fragments makes behavior depend on module-tree completeness and naming conventions.

## Test/Build Signals
- There are no standalone tests here.
- The practical signal is successful compiler-id source generation and correct downstream compiler identification during language enablement.
