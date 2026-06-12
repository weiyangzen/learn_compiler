# Research: sources/cmake/Source/cmGeneratorFileSets.h

## Purpose
`cmGeneratorFileSets.h` declares the target-level container that owns, indexes, and queries all generator file sets associated with one `cmGeneratorTarget`. The class provides the public surface for file-set type discovery, source membership lookup, source aggregation, and transitive interface property evaluation.

## Important APIs/Data Structures
- Lifecycle:
  - `cmGeneratorFileSets(cmGeneratorTarget* target, cmLocalGenerator* lg)`
  - `~cmGeneratorFileSets()`
  - copy and assignment are deleted, reflecting unique ownership of file-set objects.
- Collection/query APIs:
  - `Empty()`
  - `GetFileSetTypes()`
  - `GetInterfaceFileSetTypes()`
  - `GetAllFileSets()`
  - `GetFileSets(type)`
  - `GetInterfaceFileSets(type)`
  - `GetFileSet(name)`
- Source lookup APIs:
  - `GetAllFileSetsForSource(config, file)`
  - `GetAllFileSetsForSource(config, cmSourceFile const*)`
  - `GetFileSetForSource(config, file)`
  - `GetFileSetForSource(config, cmSourceFile const*)`
- Source aggregation APIs:
  - `GetSources(...)`
  - `GetSources(type, ...)`
  - `GetInterfaceSources(...)`
  - `GetInterfaceSources(type, ...)`
- Interface-property API:
  - `EvaluateInterfaceProperty(type, prop, eval, dagCheckerParent)`
- Private structures:
  - `FileSets`, `AllFileSets`, `SelfFileSets`, `InterfaceFileSets`
  - `MaybeInterfacePropertyExists`
  - `InfoByConfig`, containing `BuiltCache`, `FileSetCache`, and `InterfaceFileSetCache`
  - `Configs`
- Private helpers:
  - predicate-based `GetSources(...)`
  - `MaybeHaveInterfaceProperty(...)`
  - `BuildInfoCache(...)`

## Control Flow
- The interface shows three major responsibilities:
  - maintain indexed ownership of file-set objects,
  - aggregate file-set-derived source entries for local or interface use,
  - answer source/property queries with configuration-sensitive caches.
- `GetSources` overloads suggest a common internal path filtered by visibility/type predicates.
- The `Configs` cache and `BuildInfoCache` helper indicate lazy population of source membership maps keyed per build configuration.
- `MaybeHaveInterfaceProperty` exists as a fast-path check before full transitive evaluation in `EvaluateInterfaceProperty`.

## Dependencies
- Uses forward declarations for `cmSourceFile`, `cmGeneratorTarget`, `cmGeneratorFileSet`, `cmLocalGenerator`, `cmGeneratorExpressionDAGChecker`, and `cm::GenEx::{Context, Evaluation}`.
- Includes `cmTargetPropertyEntry.h` because public methods expose vectors of `std::unique_ptr<cm::TargetPropertyEntry>`.
- Uses STL containers extensively: `map`, `unordered_map`, `unordered_set`, `vector`, `string`, `function`, and `unique_ptr`.
- Includes `cm/string_view` because type-based lookups use `cm::string_view`.

## Integration Points
- This class is the public bridge between `cmGeneratorTarget` and file-set-aware consumers elsewhere in generation code.
- The API shape makes `cmGeneratorFileSet` the unit of implementation and `cmGeneratorFileSets` the unit of orchestration.
- Because it returns `TargetPropertyEntry` objects and accepts generator-expression evaluation types, it integrates directly with CMake’s deferred property-evaluation and link-interface traversal subsystems.

## Risks
- Several APIs return references to internal containers or static empty containers. Callers must not retain assumptions beyond object lifetime.
- Membership caches and property-existence memoization are mutable and configuration-sensitive, so the class assumes a mostly single-threaded generation model.
- `GetFileSetForSource` intentionally reduces a potentially many-to-many relationship down to a single pointer. Callers that need determinism or completeness should prefer `GetAllFileSetsForSource`.

## Test/Build Signals
- The header’s build signal is primarily interface stability: it couples file-set collection code to target-property entries, string-view type keys, and configuration-sensitive caches.
- Relevant integration tests should verify:
  - visibility/type partitioning,
  - source lookup with both path strings and `cmSourceFile`,
  - transitive interface-property evaluation through linked targets,
  - cache reuse across repeated configuration queries.
