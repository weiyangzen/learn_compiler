# Research: sources/cmake/Source/cmGlobalBorlandMakefileGenerator.h

## Purpose
Declares the Borland Make global generator class and its public factory/documentation surface for generator registration.

## Important APIs/data structures
- `cmGlobalBorlandMakefileGenerator : public cmGlobalUnixMakefileGenerator3`
- Registration helpers:
  - `static std::unique_ptr<cmGlobalGeneratorFactory> NewFactory()`
  - `static cmDocumentationEntry GetDocumentation()`
  - `static std::string GetActualName()`
- Overridden generator hooks:
  - `CreateLocalGenerator(...)`
  - `EnableLanguage(...)`
  - `GenerateBuildCommand(...)`
  - `PrintBuildCommandAdvice(...)`
  - `GetShortBinaryOutputDir()`
- Capability overrides:
  - `AllowNotParallel() == false`
  - `AllowDeleteOnError() == false`
  - `CanEscapeOctothorpe() == true`
  - `IsGNUMakeJobServerAware() == false`

## Control flow
The header defines the class contract and the capability matrix that the rest of CMake can query before generating or invoking builds. It makes explicit that this generator opts out of parallel and GNU make jobserver features.

## Dependencies
- Inherits from `cmGlobalUnixMakefileGenerator3`.
- Uses generator-factory and documentation declarations.
- Relies on standard library string/vector/memory types.

## Integration points
The factory method is the entry point for generator discovery, while the overrides tailor common Unix makefile behavior to the Borland toolchain. Local generator creation and build command generation are the main extension hooks.

## Risks
- The header-level capability overrides encode behavioral assumptions that must stay in sync with the implementation and actual Borland tool behavior.
- The class comment mentions `nmake`, which appears stale for a Borland generator and may mislead maintainers.

## Test/build signals
Compile-time correctness depends on matching the inherited virtual interface. Functional validation comes from the generated Borland backend observing the declared non-parallel and non-jobserver capabilities.
