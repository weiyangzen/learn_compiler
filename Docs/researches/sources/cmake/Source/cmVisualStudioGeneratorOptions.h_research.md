# Research: sources/cmake/Source/cmVisualStudioGeneratorOptions.h

## Purpose
`cmVisualStudioGeneratorOptions.h` declares the abstract option-processing layer shared by Visual Studio generators. It extends `cmIDEOptions` with tool-aware parsing, flag-table management, semantic queries, and output helpers tailored to MSBuild and Intel Fortran project emission.

## Important APIs/data structures
- `enum Tool` classifies the consumer context: compiler, resource compiler, CUDA compiler, assembler variants, linker, Fortran compiler, and C# compiler.
- The constructor accepts a `cmLocalVisualStudioGenerator`, a `Tool`, and up to two flag tables, making the class configurable for each IDE tool section.
- Public mutators include `AddTable()`, `ClearTables()`, `Parse()`, `ParseFinish()`, `PrependInheritedString()`, `Reparse()`, `FixExceptionHandlingDefault()`, `SetVerboseMakefile()`, `FixCudaCodeGeneration()`, `FixManifestUACFlags()`, and `SetConfiguration()`.
- Semantic inspection methods include `GetCharSet()`, `UsingDebugInfo()`, `UsingDebugRuntime()`, `IsWinRt()`, `IsManaged()`, and `GetConfiguration()`.
- Output methods `OutputPreprocessorDefinitions()`, `OutputAdditionalIncludeDirectories()`, and `OutputFlagMap()` provide the canonical serialization surface for subclasses.
- The pure virtual `OutputFlag()` is the key extension point. Concrete generators implement it to map normalized properties into a specific output syntax.
- Private state includes `Configuration`, `CurrentTool`, the Fortran runtime booleans, `UnknownFlagField`, and helper hooks `StoreUnknownFlag()` and `TakeFlag()`.

## Control flow
- The interface is designed for a normalize-then-emit lifecycle. Clients configure tables, parse incoming flags, run fixups and `ParseFinish()`, optionally set a configuration context, and then emit normalized values through the output helpers.
- Because `OutputFlag()` is abstract, subclasses control whether output is unconditional, conditioned on configuration, or redirected into some other representation while reusing the same parsing and normalization logic.
- `StoreUnknownFlag()` being overridden in this class means even unrecognized input participates in the lifecycle instead of being dropped; it is captured under the currently selected fallback field.

## Dependencies
- Inherits from `cmIDEOptions` and depends on `cmIDEFlagTable`, `cmGlobalVisualStudioGenerator`, `cmLocalVisualStudioGenerator`, and `cmGeneratorTarget`.
- Uses `cm::optional` because several semantic queries may legitimately have no known answer, such as runtime-library debug mode or inferred character set.

## Integration points
- This header is consumed by concrete Visual Studio target generators, especially `cmVisualStudio10TargetGenerator`, which derives an internal `cmVS10GeneratorOptions` adapter to emit project XML.
- The API sits directly between raw flag strings collected from generator state and the final project-file writer, so it is a central integration seam for adding support for new compiler/linker switches.

## Risks
- The abstraction boundary is narrow: subclasses only customize `OutputFlag()`, so all parsing and semantic fixup behavior is shared. A change intended for one generator flavor can affect every Visual Studio backend using this base class.
- Tool selection at construction time changes legality of defines/includes and downstream semantic interpretation. Passing the wrong `Tool` would produce structurally valid but semantically incorrect project properties.

## Test/build signals
- The header exposes multiple specialized fixup methods rather than one generic output pass, which signals expected test coverage around exact emitted fields for exception handling, verbosity, CUDA, manifests, and inherited-property composition.
- Optional-return semantic queries indicate callers are expected to branch on incomplete information rather than assume every flag set yields a definite Visual Studio property.
