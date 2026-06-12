# Research: sources/cmake/Source/cmGlobalGeneratorFactory.h

## Purpose
`cmGlobalGeneratorFactory.h` defines the factory abstraction used to register and instantiate concrete global generators. It separates generator discovery/documentation from actual object construction so `cmake` can enumerate available generators, expose help text, and create a selected generator by name.

## Important APIs/Data Structures
- `cmGlobalGeneratorFactory` is a pure virtual interface with methods for:
  - `CreateGlobalGenerator`;
  - `GetDocumentation`;
  - `GetGeneratorNames`;
  - `SupportsToolset`;
  - `SupportsPlatform`;
  - `GetKnownPlatforms`;
  - `GetDefaultPlatformName`.
- `cmGlobalGeneratorSimpleFactory<T>` is a template implementation that forwards nearly all behavior to static members on `T`.
- The simple factory requires the generator type to provide `GetActualName`, `GetDocumentation`, `SupportsToolset`, and `SupportsPlatform`.

## Control Flow
- Factory consumers ask for a generator by name through `CreateGlobalGenerator`.
- `cmGlobalGeneratorSimpleFactory<T>` compares the requested name against `T::GetActualName()`. On mismatch it returns `nullptr`; on match it constructs `T` with the active `cmake*`.
- Documentation and capability queries are answered without constructing a generator instance, letting command-line help and generator selection happen cheaply.

## Dependencies
- The file depends on `cmDocumentationEntry` for user-visible help text and on `cmGlobalGenerator` as the returned polymorphic base type.
- `cm/memory` is used for `cm::make_unique<T>` inside the templated simple factory.

## Integration Points
- Concrete generators expose `NewFactory()` helpers that usually return `new cmGlobalGeneratorSimpleFactory<ThatGenerator>()`.
- The surrounding generator registry can use the interface uniformly whether the generator supports platforms/toolsets or not.
- Platform defaults are intentionally abstracted here so generator-specific factory implementations could override `GetKnownPlatforms` and `GetDefaultPlatformName` when the simple template is not sufficient.

## Risks
- The simple factory assumes exact name equality against `GetActualName()`, so aliases or backward-compatible alternate names need custom handling elsewhere.
- Template-based forwarding creates a compile-time contract on static methods of `T`; missing or signature-incompatible methods become hard compile failures instead of runtime diagnostics.
- The default template returns no known platforms and an empty default platform, which is correct for many generators but wrong if a subclass forgets to provide a custom factory despite supporting platform selection.

## Test/Build Signals
- Successful generator listing/help text depends on `GetDocumentation` and `GetGeneratorNames` returning coherent values.
- Generator selection tests should verify both positive construction for the canonical name and null returns for non-matching names.
- Toolset/platform-aware generators should be validated at the factory layer because capability discovery happens before generator instance configuration.
