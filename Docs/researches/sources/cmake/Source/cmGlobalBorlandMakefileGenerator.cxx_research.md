# Research: sources/cmake/Source/cmGlobalBorlandMakefileGenerator.cxx

## Purpose
Implements the Borland-specific global makefile generator by specializing `cmGlobalUnixMakefileGenerator3` for the constraints and command syntax of Borland Make.

## Important APIs/data structures
- Constructor `cmGlobalBorlandMakefileGenerator(cmake*)`: sets generator capabilities and Borland-specific shell/make behavior flags.
- `EnableLanguage(...)`: seeds Borland-related cache definitions before delegating to the base Unix makefile generator.
- `CreateLocalGenerator(...)`: returns `cmLocalUnixMakefileGenerator3` configured for Borland quirks.
- `GenerateBuildCommand(...)`: forces non-parallel build command generation.
- `GetShortBinaryOutputDir()`: returns `_o`.
- `PrintBuildCommandAdvice(...)`: warns when callers request unsupported parallelism.

## Control flow
Construction is mostly capability configuration: it disables long dependency lines and link scripts, enables Windows shell and Borland state flags, uses `!include`, defines Windows `NULL`, and sets several command-escaping knobs. `EnableLanguage()` injects `BORLAND`, `CMAKE_GENERATOR_CC`, and `CMAKE_GENERATOR_CXX` before calling the inherited language enablement path. `CreateLocalGenerator()` produces a Unix-style local generator with Borland-specific variable-size and escaping tweaks. Build command generation delegates to the base class but always substitutes `NO_BUILD_PARALLEL_LEVEL`, and `PrintBuildCommandAdvice()` emits an explicit warning if a user requested parallel jobs.

## Dependencies
- Base generator infrastructure: `cmGlobalUnixMakefileGenerator3`, `cmGlobalGenerator`, `cmLocalUnixMakefileGenerator3`.
- CMake process state: `cmake`, `cmState`, `cmMakefile`.
- Documentation metadata: `cmDocumentationEntry`.

## Integration points
- Alters `cmState` flags through `SetWindowsShell(true)` and `SetBorlandMake(true)`, which affect downstream generator and command behavior.
- Uses the generic Unix makefile generator pipeline while swapping in Borland-compatible local generator settings.
- Exposes factory and documentation hooks used by generator discovery/selection.

## Risks
- The implementation is intentionally narrow and leans on inherited Unix makefile behavior; subtle Borland incompatibilities outside the configured flags may still surface downstream.
- Parallelism requests are silently forced off except for a warning, so callers that assume job control exists may misinterpret performance behavior.
- The hard-coded compiler names (`bcc32`) and make-program discovery script reflect older Borland tooling assumptions.

## Test/build signals
Key signals are successful generation of Borland makefiles, correct `BORLAND`/compiler cache definitions, absence of long dependency-rule output, and warning-only handling when users ask for parallel builds. Build command strings should not include active parallel job flags.
