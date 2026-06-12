# Research: sources/cmake/Source/cmGeneratorFileSets.cxx

## Purpose
`cmGeneratorFileSets.cxx` implements the collection object that owns and indexes all generator file sets for a target. It partitions file sets by visibility and type, answers source-to-file-set lookups, aggregates file-set-backed source properties, and evaluates transitive interface file-set properties across dependency graphs with cycle protection.

## Important APIs/Data Structures
- `cmGeneratorFileSets::cmGeneratorFileSets(...)` builds the per-target index of file sets, including framework-specific validation.
- Accessor APIs:
  - `GetFileSetTypes()`
  - `GetInterfaceFileSetTypes()`
  - `GetAllFileSets()`
  - `GetFileSets(type)`
  - `GetInterfaceFileSets(type)`
  - `GetFileSet(name)`
- Source-membership APIs:
  - `GetAllFileSetsForSource(config, path|cmSourceFile)`
  - `GetFileSetForSource(config, path|cmSourceFile)`
- Source aggregation APIs:
  - `GetSources(...)`
  - `GetSources(type, ...)`
  - `GetInterfaceSources(...)`
  - `GetInterfaceSources(type, ...)`
- Interface-property APIs:
  - `MaybeHaveInterfaceProperty(...)` memoizes whether a property might exist transitively.
  - `EvaluateInterfaceProperty(...)` evaluates a property across the target’s interface file sets and recursive compile-link dependencies.
- Cache structures:
  - `FileSets`: name to owned `cmGeneratorFileSet`.
  - `AllFileSets`: stable pointer list over all owned file sets.
  - `SelfFileSets` and `InterfaceFileSets`: type-indexed pointer vectors.
  - `MaybeInterfacePropertyExists`: memo table keyed by `type::prop@config`.
  - `Configs`: config to `InfoByConfig`, where `InfoByConfig` contains `FileSetCache`, `InterfaceFileSetCache`, and `BuiltCache`.
- Internal helper `GetInterfaceFiles(...)` recursively gathers dependency-provided interface files for types whose metadata declares dependency lookup.

## Control Flow
- Construction performs two passes:
  - private/self file sets are created first, validated against Apple framework compatibility, indexed by name, appended to `AllFileSets`, and placed into `SelfFileSets` by type.
  - interface file sets are then processed; existing self-owned instances are reused when names overlap, otherwise new objects are created and added to `AllFileSets`, then indexed into `InterfaceFileSets`.
- `GetFileSets` and `GetInterfaceFileSets` return a shared empty vector when no matching type exists, avoiding null checks at call sites.
- `GetAllFileSetsForSource` ensures the per-config cache is built, then checks local file-set membership first and inherited interface membership second.
- `GetSources(includePredicate, ...)` is the central aggregation helper. Public `GetSources` and `GetInterfaceSources` overloads simply supply predicates for self/interface visibility and optional type filtering.
- `MaybeHaveInterfaceProperty` is a pruning step:
  - consult or create a memo-table entry,
  - check local interface file sets for a non-empty raw property,
  - if absent, recurse through compile-use link interface libraries unless the dependency list is head-sensitive, in which case it conservatively returns true.
- `EvaluateInterfaceProperty` first uses `MaybeHaveInterfaceProperty` to skip hopeless traversals, then:
  - constructs a `cmGeneratorExpressionDAGChecker`,
  - handles self-reference, cyclic-reference, and already-seen states,
  - evaluates the raw property on each local interface file set,
  - recursively evaluates the same property on linked dependency targets, propagating context-sensitive and head-sensitive flags back into the caller’s `cm::GenEx::Evaluation`.
- `BuildInfoCache(config)` populates local source membership by evaluating each owned file set’s files, then recursively collects dependency-provided interface files from implementation link libraries into `InterfaceFileSetCache`. The `BuiltCache` flag prevents repeated full recomputation per configuration.

## Dependencies
- Depends directly on `cmGeneratorFileSet`, `cmGeneratorTarget`, `cmLocalGenerator`, `cmFileSet`, `cmFileSetMetadata`, `cmTarget`, `cmSourceFile`, `cmGeneratorExpression`, `cmGeneratorExpressionNode`, `cmGeneratorExpressionDAGChecker`, `cmGenExContext`, `cmGenExEvaluation`, `cmLinkItem`, `cmList`, `cmSystemTools`, and `cmValue`.
- Uses `cm::keys` from `cmext/algorithm` to expose currently indexed file-set types.
- Relies on target link-interface/query APIs such as `GetLinkInterfaceLibraries(...)` and `GetLinkImplementationLibraries(...)` to traverse dependency graphs.
- Diagnostics route through `cmMakefile` and DAG checker reporting.

## Integration Points
- This is the target-level coordination layer above `cmGeneratorFileSet`; callers that need all file sets for a target interact here rather than with individual file sets.
- `EvaluateInterfaceProperty` plugs file-set properties into the same transitive property-evaluation model used by target link interfaces, including DAG checks and dependent-expression evaluation.
- `BuildInfoCache` and `GetAllFileSetsForSource` support source-file ownership queries, which likely feed IDE integration, installation/export logic, or compile-rule generation that needs to know which file set a source belongs to.
- Framework validation during construction enforces platform-specific file-set constraints before later build-generation phases consume the collection.

## Risks
- `GetFileSetForSource` returns the first element of an `unordered_set`, so if a file can appear in multiple file sets the chosen result is not deterministic by insertion order guarantees.
- `MaybeInterfacePropertyExists` memoizes by `type`, `prop`, and config, but not by head target. The implementation compensates by conservatively returning true when the link interface is head-sensitive, but that can increase downstream work.
- `BuildInfoCache` and `GetInterfaceFiles` recursively evaluate dependency file sets and can become expensive on large link graphs.
- Construction continues after framework incompatibility by issuing a fatal error message and `continue`-ing. That keeps the object partially populated, so callers must rely on the surrounding CMake error model to stop generation appropriately.
- The comments mention “dependents” while traversing dependency caches; understanding directionality requires care because local lookups mix own file sets with interface file sets imported from linked targets.

## Test/Build Signals
- Useful behavioral signals for this file include:
  - framework targets rejecting unsupported file-set types,
  - local and interface file sets being indexed separately by type,
  - transitive interface property evaluation stopping on DAG checker self-reference,
  - cycle handling skipping repeated references without hard failure,
  - per-config source caches resolving both direct file sets and linked dependency interface file sets,
  - property evaluation propagating `HadContextSensitiveCondition` and `HadHeadSensitiveCondition`.
- There are no direct tests here, but integration tests should cover source lookup by path, type-filtered source aggregation, and recursive interface-property evaluation across linked targets.
