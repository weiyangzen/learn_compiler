# Research: sources/cmake/Source/cmExternalMakefileProjectGenerator.cxx

## Purpose
Implements the minimal shared behavior for CMake “extra generators” that emit IDE project files on top of makefile- or ninja-based primary generators.

## Important APIs/Data Structures
- `EnableLanguage` is a default no-op hook for subclasses.
- `CreateFullGeneratorName` concatenates primary and extra generator names.
- `Open` is a default no-op that subclasses may override.
- `cmExternalMakefileProjectGeneratorFactory` stores name, documentation, and supported global generators.
- `AddSupportedGlobalGenerator` records primary generators a factory can pair with.

## Control Flow
There is little runtime logic here. The base class accepts a global generator pointer, exposes a common naming helper, and leaves actual project-file generation/opening to subclasses. Factory objects are constructed with metadata, then queried by generator registration code to discover supported pairings.

## Dependencies
- `cmStringAlgorithms` for `cmStrCat`.
- Standard utility support and forward declarations.

## Integration Points
Every extra IDE generator in this subset inherits this base and relies on the factory API to advertise itself. The naming helper is used when CMake presents combined generator names such as `"Eclipse CDT4 - Ninja"`.

## Risks
- The default `Open` behavior always returns false, so subclasses must override it if IDE launching is expected.
- The base class does not enforce any invariant on `GlobalGenerator`; subclasses assume it is initialized before `Generate`.
- Supported-generator compatibility is purely declarative in the factory layer.

## Test/Build Signals
Build signals are mostly inheritance and factory-API compatibility. Useful tests would validate combined generator-name formatting, factory metadata registration, and subclass overrides for `Open`/`EnableLanguage`.
