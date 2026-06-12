# Research: sources/cmake/Source/cmGhsMultiTargetGenerator.h

## Purpose
Declares the target-level generator used by the Green Hills MULTI backend to render one CMake target into GPJ project artifacts.

## Important APIs/data structures
- Constructor `cmGhsMultiTargetGenerator(cmGeneratorTarget* target)` binds generation to one target.
- `Generate()` is the public entry point.
- Private helpers divide the work into target metadata emission, compiler/link settings, build events, source handling, file-set handling, and custom command ordering.
- Internal state:
  - `cmGeneratorTarget* GeneratorTarget`
  - `cmLocalGhsMultiGenerator* LocalGenerator`
  - `cmMakefile* Makefile`
  - `std::map<std::string, std::string> FlagsByLanguage`
  - `std::map<std::string, std::string> DefinesByLanguage`
  - `std::string TargetNameReal`
  - `GhsMultiGpj::Types TagType`
  - `std::string const Name`
  - `std::string ConfigName`

## Control flow
The header outlines a staged generation pipeline: classify and generate the target, emit target specifics, compute and write compile/link state, emit build-event helpers, then walk sources and custom commands. It also exposes a DFS-based helper pair for custom command ordering, which signals that ordering correctness is a first-class concern in this backend.

## Dependencies
- C++ containers and `cm::string_view`.
- Green Hills tag type from `cmGhsMultiGpj.h`.
- Forward declarations for generator, target, makefile, custom command, source file, and file-set types.

## Integration points
The class sits between high-level target metadata and the global Green Hills generator. The header makes that explicit by depending on both target-level (`cmGeneratorTarget`) and global/local generator abstractions.

## Risks
- The class stores raw pointers to generator and makefile state owned elsewhere, so lifetime assumptions must remain valid during generation.
- The header exposes a broad private surface, which reflects a complex emitter and makes future refactors more difficult if behavior needs to be split into reusable components.

## Test/build signals
Compilation proves interface compatibility with the surrounding generator stack. Functional signals are all in generated GPJ behavior and in the implementation’s per-helper paths.
