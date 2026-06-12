# Research: sources/cmake/Source/cmExternalMakefileProjectGenerator.h

## Purpose
Declares the common interface and factory abstraction for CMake extra generators that produce IDE project files from an already generated makefile/ninja build tree.

## Important APIs/Data Structures
- `cmExternalMakefileProjectGenerator` defines `SetGlobalGenerator`, `Generate`, `EnableLanguage`, `Open`, `SetName`, and `GetSupportedGlobalGenerators`.
- Protected members hold `SupportedGlobalGenerators`, `GlobalGenerator`, and `Name`.
- `cmExternalMakefileProjectGeneratorFactory` carries user-facing metadata plus supported primary generators and a virtual constructor.
- `cmExternalMakefileProjectGeneratorSimpleFactory<T>` is a convenience template that instantiates a concrete generator and copies the registered name into it.

## Control Flow
CMake’s generator-selection layer instantiates factories, matches them with supported primary generators, creates concrete extra-generator instances, injects the global generator pointer, and then calls `Generate`. Optional IDE opening uses `Open`.

## Dependencies
- Standard memory/string/vector headers.
- Forward declarations for `cmGlobalGenerator` and `cmMakefile`.

## Integration Points
This header is the central contract for `cmExtraCodeBlocksGenerator`, `cmExtraCodeLiteGenerator`, `cmExtraEclipseCDT4Generator`, `cmExtraKateGenerator`, and `cmExtraSublimeTextGenerator` in this subset.

## Risks
- Subclasses rely on the base pointer to `GlobalGenerator` being set before any work starts.
- The factory template performs raw `new T` inside a `unique_ptr`; constructor side effects of `T` must remain cheap and exception-safe.
- There is no compile-time enforcement that a subclass fills `SupportedGlobalGenerators`; missing registration is a runtime discoverability issue.

## Test/Build Signals
Compilation across all extra generators is the main signal. Runtime tests should validate factory registration, generator-name composition, and successful subclass generation dispatch through the abstract interface.
