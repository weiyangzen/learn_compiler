# Research: sources/cmake/Source/cmGlobalJOMMakefileGenerator.h

## Purpose
`cmGlobalJOMMakefileGenerator.h` declares the JOM makefile generator, a `cmGlobalUnixMakefileGenerator3` subclass that presents JOM as an NMake-compatible backend with a distinct generator name and custom build-command handling.

## Important APIs/Data Structures
- Public identity surface: `GetName`, `GetActualName`, `GetDocumentation`, and `NewFactory()`.
- Generation-related overrides: `EnableLanguage`, `IsGNUMakeJobServerAware`, and protected `GenerateBuildCommand`.
- Private override `PrintCompilerAdvice` customizes missing-compiler diagnostics.

## Control Flow
- The header shows a thin specialization strategy: most behavior is inherited from the Unix makefile generator base, while this class only alters compiler defaults, command generation, and user messaging.
- `IsGNUMakeJobServerAware` explicitly returns `false`, clarifying that any higher-level parallelism integration should not assume GNU make jobserver semantics.

## Dependencies
- Inherits from `cmGlobalUnixMakefileGenerator3` and uses the factory abstraction from `cmGlobalGeneratorFactory.h`.
- Forward declarations for `cmMakefile` and `cmake` indicate configuration/build ownership remains in the broader generator framework.

## Integration Points
- The generator is discoverable through the factory returned by `NewFactory()`.
- Its canonical name intentionally includes `NMake Makefiles` so existing scripts/tests that key off that naming convention keep working.
- The protected build-command override plugs into the generic `cmake --build` pathway inherited from the global generator hierarchy.

## Risks
- The compatibility-oriented name can hide behavioral differences from true NMake, which is useful for scripts but can confuse feature expectations.
- Because the class only overrides a small slice of behavior, any JOM-specific edge case not covered by those overrides falls back to the Unix makefile/NMake-style base behavior.

## Test/Build Signals
- Generator enumeration should expose `NMake Makefiles JOM` with JOM-specific documentation text.
- Tests should verify `IsGNUMakeJobServerAware` is false and that build-command generation remains the main specialization point rather than separate generation logic.
- The explicit compiler-advice override indicates diagnostics for Visual C++ environment setup are part of the expected observable behavior.
