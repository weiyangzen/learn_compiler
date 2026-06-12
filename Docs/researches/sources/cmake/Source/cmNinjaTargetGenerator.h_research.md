# Research: sources/cmake/Source/cmNinjaTargetGenerator.h

## Purpose

`cmNinjaTargetGenerator.h` declares the shared base class for all per-target Ninja emitters in CMake. It defines the common API for generating one target in one configuration and centralizes object compilation, dependency scanning, path conversion, bundle-content support, compile-command export, and per-config bookkeeping so subclasses only need to specialize final target behavior.

## Important APIs and Data Structures

The type hierarchy is explicit: `cmNinjaTargetGenerator` derives from `cmCommonTargetGenerator`, and `New(cmGeneratorTarget*)` is the factory that hides target-type dispatch from callers.

The public surface is intentionally small:

- `New`
- constructor/destructor
- pure virtual `Generate(config)`
- `GetTargetName`
- shell/path helpers `ConvertToOutputFormatForShell`, `AddDepfileBinding`, `RemoveDepfileBinding`

Most useful behavior is protected for subclasses:

- stream/global/local accessors
- rule-name builders for compile, scan, dyndep, and module emission rules
- object compile metadata computation (`ComputeFlagsForObject`, `ComputeDefines`, `ComputeIncludes`)
- path builders for objects, BMIs, preprocessed sources, dyndep files, and target outputs
- rule/build emitters (`WriteLanguageRules`, `WriteCompileRule`, `WriteObjectBuildStatements`, `WriteObjectBuildStatement`, `WriteSwiftObjectBuildStatement`, `WriteCxxModuleBmiBuildStatement`, `WriteTargetDependInfo`)
- compile-command exporters and cleanup helpers

The header also defines the subclass-facing config state. `ByConfig` stores object lists, language scanning outputs, imported C++ module lookup data, Swift output-map JSON, extra generated files, a macOS content generator callback, and the final Swift module output path.

## Control Flow

The declared APIs show a layered generation model:

1. factory selection happens once per target
2. subclasses call shared language-rule and object-build helpers
3. the base class accumulates `Configs[config]` state as object/scanning generation proceeds
4. subclasses consume that state later when writing final target-level edges

The nested `MacOSXContentGeneratorType` callback is a notable control-flow bridge: bundle content scanning is driven by the base object-generation path, but final copy-edge emission is delegated back through a config-aware functor bound to the owning target generator.

## Dependencies

The header depends on:

- `cmGlobalNinjaGenerator` and `cmCommonTargetGenerator` for generator infrastructure
- `cmImportedCxxModuleInfo` and `cm3p/json::Value` for module and Swift bookkeeping
- `cmOSXBundleGenerator` for bundle content integration
- `cmNinjaTypes.h` for canonical Ninja rule/build/container types

It forward-declares high-traffic generator classes to keep compile-time coupling manageable.

## Integration Points

This header is the contract consumed by both `cmNinjaNormalTargetGenerator` and `cmNinjaUtilityTargetGenerator`. It is also the point where the global Ninja generator, local Ninja generator, compile command exporter, bundle generator, and dependency scanner metadata all intersect. Anything that needs target-level Ninja output eventually goes through this abstraction.

## Risks

Because this base class owns both behavior and long-lived per-config state, changes to one helper often affect later consumers indirectly. The `Configs` map is especially sensitive: if a new code path forgets to populate `Objects`, `ScanningInfo`, or `ExtraFiles`, downstream link or dyndep generation will silently degrade. The large protected API also makes inheritance convenient but increases the risk of subclasses depending on subtle sequencing assumptions.

## Test/Build Signals

The main signals are architectural: every subclass must satisfy `Generate`, and generated targets should expose consistent object lists, dyndep metadata, extra file outputs, and bundle content callbacks per configuration. Regression tests that compare generated Ninja files for multi-config, module-aware, Swift, and Apple-bundle targets provide the strongest evidence that this contract remains coherent.
