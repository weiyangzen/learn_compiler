# Research: sources/cmake/Source/cmGlobalWatcomWMakeGenerator.h

## Purpose
Declares the Watcom WMake global generator. The header defines the factory hook, public generator identity, language/system setup overrides, and the explicit capability limits around parallelism and delete-on-error behavior.

## Important APIs/Data Structures
- `cmGlobalWatcomWMakeGenerator : public cmGlobalUnixMakefileGenerator3` is the main class.
- `NewFactory()` uses `cmGlobalGeneratorSimpleFactory` to register the generator.
- `GetName()` and `GetActualName()` expose the stable generator name `Watcom WMake`.
- `GetDocumentation()` returns the generator documentation entry.
- `SetSystemName(...)` and `EnableLanguage(...)` provide configuration-time specialization.
- `AllowNotParallel()`, `AllowDeleteOnError()`, and `IsGNUMakeJobServerAware()` all return `false`, advertising important backend limitations.
- `GetShortBinaryOutputDir()` customizes object-output naming.
- Protected `GenerateBuildCommand(...)` and `PrintBuildCommandAdvice(...)` tailor build invocation behavior.

## Control Flow
Consumers instantiate this generator through `NewFactory()`, then use the overridden language/system setup hooks during configure. Build-launch requests route through the protected command generator and advice printer, which are specialized for WMake’s limited feature set.

## Dependencies
- Inherits from `cmGlobalUnixMakefileGenerator3`.
- Uses `cmBuildOptions`, `cmGlobalGeneratorFactory`, and standard generator command types.
- Keeps implementation dependencies small in the header; the behavior is mostly established in the `.cxx` file.

## Integration Points
- The factory makes this generator discoverable by CMake’s global generator registry.
- Capability methods tell generic build-launch code that WMake is neither GNU jobserver-aware nor safely parallelizable under this backend.

## Risks
- The header hardcodes several backend limitations, so any future WMake feature expansion would need coordinated changes in both generic build-launch code and this class.
- Because the public interface is narrow, most behavioral changes must happen in the implementation without breaking inherited Unix makefile assumptions.

## Test/Build Signals
- Factory signal: selecting `Watcom WMake` should instantiate this class through the simple factory.
- Capability signal: generic code should treat this generator as non-parallel and not supporting delete-on-error semantics.
- Output signal: object/output path shortening is expected through `GetShortBinaryOutputDir()`.
