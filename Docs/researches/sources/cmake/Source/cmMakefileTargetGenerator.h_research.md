# Research: sources/cmake/Source/cmMakefileTargetGenerator.h

## Purpose
Declares the abstract base class for Unix Makefile target generation. It defines the common state and helper operations needed to emit object compilation, linking, cleaning, dependency scanning, custom-command driving, and macOS bundle content rules.

## Important APIs/data structures
- Abstract entry point: `virtual void WriteRuleFiles() = 0`.
- Factory: `static std::unique_ptr<cmMakefileTargetGenerator> New(cmGeneratorTarget*)`.
- Link/object helpers: `CreateLinkLibs`, `CreateObjectLists`, `CreateLinkScript`, `CreateResponseFile`, `CreateLinkLineComputer`.
- Rule emitters: `WriteTargetBuildRules`, `WriteCommonCodeRules`, `WriteTargetCleanRules`, `WriteTargetLinkDependRules`, `WriteTargetDependRules`, `WriteObjectRuleFiles`, `GenerateCustomRuleFile`.
- State includes stream handles, file-path members, target name info, clean/object/custom-output sets, progress counters, and `CustomCommandDriveType`.

## Control flow
- The interface is designed so derived classes call shared setup helpers, then contribute their own final target-specific build rules.
- `CustomCommandDriveType` shows three distinct dependency-driving modes: during build, during depend scanning, or on utility targets.
- The nested `MacOSXContentGeneratorType` provides callback-style integration with `cmOSXBundleGenerator`.

## Dependencies
- Inherits from `cmCommonTargetGenerator`.
- Couples to `cmGeneratorTarget`, Unix makefile generators, `cmLinkLineComputer`, `cmOSXBundleGenerator`, `cmSourceFile`, and `cmStateDirectory`.

## Integration points
- Concrete derived classes include the executable, library, and utility makefile target generators.
- The factory contract is central: callers ask for a generator by target type and receive the correct backend implementation.

## Risks
- The header exposes a very large protected API surface, which indicates broad subclass dependence and raises change-safety costs.
- Many members are mutable generation state rather than pure inputs, so ordering assumptions in implementations matter.

## Test/build signals
- Compile-time signals include correct override resolution and visibility of all helper declarations to derived generators.
- Runtime tests should confirm the factory selects the expected subclass and that shared state is initialized consistently before derived rule emission.
