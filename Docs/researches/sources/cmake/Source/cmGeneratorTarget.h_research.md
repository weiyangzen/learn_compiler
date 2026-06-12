# Research: sources/cmake/Source/cmGeneratorTarget.h

## Purpose

`cmGeneratorTarget.h` declares the generate-time view of a CMake target. `cmGeneratorTarget` sits between the configure-time `cmTarget` model and backend generators, exposing artifact naming, source classification, usage-requirement expansion, link closure computation, file set handling, PCH/module support, and many cache-backed queries used during generation.

## Important APIs And Data Structures

- `cmGeneratorTarget`: the central class, constructed from `cmTarget*` and `cmLocalGenerator*`.
- Source-facing APIs: `GetSourceFiles`, `GetKindedSources`, `GetAllConfigSources`, `GetAllConfigCompileLanguages`, `GetFileSetForSource`.
- Link-facing APIs: `GetLinkInformation`, `GetLinkInterface`, `GetLinkImplementation`, `GetLinkClosure`, `GetLinkDirectories`, `GetLinkOptions`, `GetLinkDepends`.
- Usage-requirement APIs: `GetIncludeDirectories`, `GetCompileOptions`, `GetCompileDefinitions`, `GetCompileFeatures`, `GetPrecompileHeaders`.
- Header/module helpers: `AddHeaderSetVerification`, `ResolveHeaderLanguage`, `GenerateStubForLanguage`, `DiscoverSyntheticTargets`, `NeedCxxModuleSupport`.
- Key structures include `SourceKind`, `KindedSources`, `AllConfigSource`, `LinkClosure`, `TransitiveProperty`, `ImportInfo`, `OutputInfo`, `ModuleDefinitionInfo`, `CustomTransitiveProperties`, and many per-config caches.

## Control Flow

This header defines the class surface and the cache topology rather than executable flow. The design is strongly lazy: most getters imply "compute once per config/language/head target, then cache". The declaration also shows explicit invalidation points such as `ClearSourcesCache` and `ClearLinkInterfaceCache`, plus recursion-sensitive queries like source expansion, property evaluation, output naming, and link closure computation that are implemented in the companion `.cxx` files.

## Dependencies

The header depends on core generator-layer types and value wrappers: `cmLinkItem`, `cmList`, `cmObjectLocation`, `cmPolicies`, `cmSourceFile`, `cmStandardLevel`, `cmTargetPropertyEntry`, `cmValue`, `cm::optional`, and `cm::string_view`. It forward-declares major collaborators such as `cmLocalGenerator`, `cmGlobalGenerator`, `cmTarget`, `cmMakefile`, `cmGeneratorFileSet`, and `cmComputeLinkInformation`.

## Integration Points

- Backend generators call these APIs to derive paths, flags, and dependency closures.
- Property-evaluation code in specialized translation units populates caches declared here.
- File-set, PCH, C++20 modules, and synthetic-target support all hang off this class surface.
- Command implementations like `get_target_property()` eventually read data that `cmGeneratorTarget` computes or exposes.

## Risks

- The class owns many mutable caches keyed by config, language, and head target; stale invalidation would misgenerate build rules.
- Several methods expose recursion-prone queries over generator expressions and transitive link graphs.
- The interface is broad and policy-sensitive, so behavior can shift subtly with target type, generator, or policy state.

## Test/Build Signals

- Cache-backed getters imply regression surfaces around repeated calls, configuration changes, and source mutations.
- The public API surface shows dedicated paths for Apple bundles, device linking, imported targets, header verification, and module support, so generator tests should exercise each specialization.
- Presence of explicit invalidators and diagnostic-oriented helpers suggests tests should cover reconfiguration and self-referential property failures.
