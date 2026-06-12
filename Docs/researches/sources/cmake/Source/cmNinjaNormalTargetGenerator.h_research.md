# Research: sources/cmake/Source/cmNinjaNormalTargetGenerator.h

## Purpose

`cmNinjaNormalTargetGenerator.h` declares the Ninja target generator used for CMake targets that produce normal build artifacts: executables and most library types, plus object libraries and the special interface-library-with-modules case. The header defines the public generation entry point and the private helper surface that splits object compilation, link-rule emission, device-linking, and target-name resolution into explicit stages.

## Important APIs and Data Structures

The central API is `class cmNinjaNormalTargetGenerator : public cmNinjaTargetGenerator`. Its only public behavior is construction, destruction, and `Generate(std::string const& config)`, reflecting that callers select the generator polymorphically and then ask it to emit Ninja content for one configuration.

Private helpers encode the class's responsibilities:

- naming helpers: `LanguageLinkerRule`, `LanguageLinkerDeviceRule`, CUDA-specific rule name helpers, `TextStubsGeneratorRule`
- orchestration helpers: `WriteLanguagesRules`, `WriteLinkRule`, `WriteDeviceLinkRules`
- build-edge writers: `WriteLinkStatement`, `WriteDeviceLinkStatement`, `WriteDeviceLinkStatements`, `WriteNvidiaDeviceLinkStatement`, `WriteObjectLibStatement`, `WriteCxxModuleLibraryStatement`
- command producers: `ComputeLinkCmd`, `ComputeDeviceLinkCmd`
- metadata helpers: `TargetNames`, `TargetLinkLanguage`, `GetVisibleTypeName`, `CheckUseResponseFileForLibraries`

`DeviceLinkObject` is the only explicit data member introduced by the subclass. It stores the generated CUDA device-link object path so the final link step can consume it.

## Control Flow

The declaration suggests a high-level pipeline:

1. `Generate` validates target state and invokes `WriteLanguagesRules`.
2. Base-class object build generation is reused through inherited helpers.
3. Depending on target type, the generator either writes an object-library phony target, a module-only interface target, or full device-link plus link statements.
4. Link-rule and build-statement helpers separate rule definition from build-edge emission, which lets the implementation share one rule across multiple edges/configurations.

The split between rule-name helpers and writer helpers is important: Ninja rules are global entities keyed by names, while build statements are per-output edges.

## Dependencies

The header depends on `cmGeneratorTarget` for target-type information and naming, and on `cmNinjaTargetGenerator` for all shared Ninja-target facilities. The use of `cmGeneratorTarget::Names` in `TargetNames` shows that this class is tightly coupled to CMake's target naming model rather than raw file names.

## Integration Points

This class is instantiated by `cmNinjaTargetGenerator::New` when a target type should produce full linkable outputs. It acts as the target-specific layer between the base Ninja object compilation machinery and the global Ninja generator's rule/build emission APIs. The header also exposes the subclass boundary that other files rely on when selecting behavior by target kind.

## Risks

The private API surface is broad, which makes the class easy to extend but also easy to desynchronize: a new platform or language feature may need coordinated changes in rule naming, command computation, build-edge emission, and target-alias handling. The single `DeviceLinkObject` member also hints that CUDA state is threaded imperatively through generation order, so calling helpers in the wrong sequence would produce incomplete link edges.

## Test/Build Signals

Header-level signals are compile-time and architecture-oriented: subclasses must still satisfy the pure virtual `Generate` contract from the base type, and the declared helpers imply unit coverage should exercise ordinary link generation, object-library phony outputs, C++-module interface targets, and CUDA device-link paths. Any implementation change that removes or misorders these helper roles is likely to break multi-platform Ninja generation.
