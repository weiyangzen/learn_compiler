# Research: sources/cmake/Source/cmFileAPIToolchains.cxx

## Purpose
This file implements the File API `toolchains` object emitter. It serializes enabled-language compiler metadata and related implicit toolchain settings out of CMake variables into a JSON description.

## Important APIs/Data Structures
- `cmFileAPIToolchainsDump(cmFileAPI&, unsigned int)` is the exported entry point.
- `Toolchains` is the local worker class that owns dumping.
- `ToolchainVariable` describes how one CMake variable maps to one JSON key, including whether the source value is a list and whether empty values should be omitted.
- `DumpToolchain`, `DumpToolchainVariables`, and `DumpToolchainVariable` turn `CMAKE_<LANG>_*` variables into structured JSON.
- Static variable tables describe compiler identity fields, implicit include/link settings, and source file extensions.

## Control Flow
- The public function constructs `Toolchains` and returns `Dump()`.
- `Dump()` emits a JSON object with a `toolchains` array.
- `DumpToolchains()` iterates `GetEnabledLanguages()` from the global CMake state and emits one toolchain object per language.
- `DumpToolchain()` reads the first makefile from the global generator, emits `language`, nests compiler identity fields under `compiler`, adds `compiler.implicit`, and attaches `sourceFileExtensions`.
- `DumpToolchainVariable()` forms the concrete variable name `CMAKE_<LANG>_<SUFFIX>`, reads it from the makefile, and either emits a scalar string or a JSON array based on `ToolchainVariable`.

## Dependencies
- Depends on `cmFileAPI`, `cmake`, `cmGlobalGenerator`, `cmMakefile`, and `cmState` to reach enabled languages and variable definitions.
- Uses `cmList` for semicolon-list expansion and `cmStringAlgorithms` for variable-name assembly.
- Uses `cmValue` and `cm3p/json/value.h` for optional value access and JSON emission.

## Integration Points
- This backend feeds File API clients that need compiler path, id, version, target triple, implicit include/link search paths, and recognized source extensions.
- Its schema is coupled to the names and meanings of `CMAKE_<LANG>_*` variables populated during toolchain detection.
- Because it reads from the first makefile, it assumes toolchain variables are global enough to represent the whole build.

## Risks
- Toolchain completeness depends entirely on which language variables were defined during configuration; absent or empty definitions silently produce sparse JSON.
- The file stores the requested object version but does not branch on it beyond keeping the value alive, so future schema versioning will need explicit implementation work.
- Using only the first makefile is convenient but assumes no per-directory divergence in relevant toolchain variables.

## Test/Build Signals
- Good File API tests cover multiple enabled languages, missing optional variables, and correct list expansion for implicit include/link data.
- Build-time compatibility depends on stable `GetEnabledLanguages()` and variable naming conventions in the toolchain detection pipeline.
