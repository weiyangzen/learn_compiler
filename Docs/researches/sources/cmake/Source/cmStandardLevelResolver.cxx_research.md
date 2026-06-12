# Research: sources/cmake/Source/cmStandardLevelResolver.cxx
## Purpose
Implements CMake's logic for mapping language standards and compile features to compiler flag definitions, effective standard levels, and target property updates.

## Important APIs/Data Structures
The private `StandardLevelComputer` holds a language name plus ordered numeric/string standard tables. `StandardComputerMapping` binds that helper to `C`, `CXX`, `CUDA`, `OBJC`, `OBJCXX`, and `HIP`. Feature discovery uses the generated `FOR_EACH_*_FEATURE` macro tables and helper methods such as `CompileFeatureStandardLevel`, `HaveStandardAvailable`, and `GetNewRequiredStandard`.

## Control Flow
`GetCompileOptionDef` and `GetEffectiveStandard` inspect `CMAKE_<LANG>_STANDARD_DEFAULT`, target standard properties, extension mode, and policy `CMP0128` to decide whether to emit a flag, decay to an older supported flag, or return nothing. Feature-oriented paths first classify the feature by language, verify that the language is enabled and the compiler advertises the feature, compute the minimum standard level, and optionally rewrite `<LANG>_STANDARD` on the target.

## Dependencies
Depends on generator and target APIs (`cmGeneratorTarget`, `cmTarget`, `cmMakefile`, `cmGlobalGenerator`), policy handling, compile-feature macro definitions, string helpers, `cmList`, and the `cmake` messaging/error system.

## Integration Points
This code sits in the middle of target generation: callers ask it for compile option variables, effective standards, or whether a feature request is legal. It integrates target properties, cache-like makefile definitions, and compiler feature metadata produced elsewhere in CMake.

## Risks
The file explicitly notes that `GetCompileOptionDef` and `GetEffectiveStandard` mirror each other, so logic drift between them is a maintenance risk. It also mixes hard failures, returned errors, and silent empty-string fallbacks; invalid standard strings, unset compiler defaults, or unsupported features can become fatal configuration errors. `IsLaterStandard` uses `std::stoi` without local error handling.

## Test/Build Signals
Assertions check table consistency, and many error paths report `FATAL_ERROR` or `INTERNAL_ERROR`, which are useful configuration-time signals. Successful builds also depend on the generated feature macro tables and the presence of `CMAKE_<LANG>_*` definitions for the active compiler.
