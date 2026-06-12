# Research: sources/cmake/Source/cmGeneratorFileSet.h

## Purpose
`cmGeneratorFileSet.h` declares the generator-side representation of a single `cmFileSet`. The class wraps a logical file set with generator-expression compilation, per-configuration caches, and APIs for exposing evaluated directories, files, and compile-related properties to the rest of CMake’s target-generation pipeline.

## Important APIs/Data Structures
- Construction: `cmGeneratorFileSet(cmGeneratorTarget const*, cmFileSet const*)` binds a file set to its owning generator target.
- Metadata APIs: `GetName`, `GetType`, `GetVisibility`, `IsForSelf`, `IsForInterface`, `CanBeIncluded`, `GetTarget`, `BelongsTo`, `GetFileSet`, and `GetProperty`.
- Evaluated property APIs:
  - `GetIncludeDirectories(...)`
  - `GetInterfaceIncludeDirectories(...)`
  - `GetCompileOptions(...)`
  - `GetInterfaceCompileOptions(...)`
  - `GetCompileDefinitions(...)`
  - `GetInterfaceCompileDefinitions(...)`
- Raw entry accessors: `GetDirectoryEntries()` and `GetFileEntries()`.
- File-set materialization APIs:
  - `GetSources(...)`
  - `GetDirectories(...)`
  - `GetFiles(...)`
  - `CompileFileEntries()`
  - `CompileDirectoryEntries()`
  - `EvaluateDirectoryEntries(...)`
  - `EvaluateFileEntry(...)`
- Important stored data:
  - `Target` and `FileSet` identify ownership and source data.
  - `CompiledDirectoryEntries` and `CompiledFileEntries` cache parsed generator expressions.
  - six `TargetPropertyEntries` vectors hold property-entry wrappers for include directories/options/definitions.
  - six `ConfigAndLanguageToBTStrings` maps cache evaluated property results keyed by `(config, language)`.

## Control Flow
- The interface implies a layered workflow:
  - construction binds immutable source objects,
  - compile methods lazily parse generator expressions from raw entries,
  - evaluate methods resolve those expressions in a `cm::GenEx::Context`,
  - higher-level getters return normalized values or `TargetPropertyEntry` wrappers.
- Separation between `Compile*` and `Evaluate*` methods indicates that the same parsed expressions may be reused across multiple target/configuration queries.
- The `GetSources` API returns `TargetPropertyEntry` objects rather than plain file strings, aligning file sets with the generic deferred-property evaluation path used elsewhere in target generation.

## Dependencies
- Depends on `cmFileSetMetadata.h` for file-set visibility enums.
- Depends on `cmGeneratorExpression.h` for `cmCompiledGeneratorExpression`.
- Depends on `cmTargetPropertyEntry.h`, `cmListFileCache.h`, and `cmValue.h` for property/backtrace/value plumbing.
- Uses forward declarations for `cmFileSet`, `cmGeneratorTarget`, `cmGeneratorExpressionDAGChecker`, and `cm::GenEx::Context` to keep the header relatively light.
- STL dependencies are mostly maps, vectors, strings, pairs, and `unique_ptr`.

## Integration Points
- `cmGeneratorFileSets` aggregates instances of this class and relies on its APIs for source discovery, interface-property traversal, and source-to-file-set caching.
- Callers evaluating target properties or source membership depend on the context-sensitive information returned by `GetDirectories` and `GetFiles`.
- The backtrace-carrying `BT<std::string>` results connect file-set-derived options and include directories to CMake’s diagnostic system.

## Risks
- The class is movable but not copyable. Any container or ownership change must preserve the lifetime of compiled expressions and emitted property entries.
- Most caches are `mutable`, which is convenient for logically const query APIs but makes thread-safety assumptions explicit: concurrent reads that populate caches would not be safe without external serialization.
- `GetDirectories` and `GetFiles` return `bool` context-sensitivity flags alongside payloads. Callers must honor those flags; ignoring them could cause stale or incorrect propagation of buildsystem dependencies.

## Test/Build Signals
- Structural build signals include the public API’s dependency on generator-expression types and backtrace-aware strings, which means compilation will fail quickly if surrounding interfaces drift.
- Relevant tests for this header’s contract are integration tests proving:
  - file sets can be queried both as raw entries and evaluated results,
  - property getters are configuration/language dependent,
  - source enumeration preserves context sensitivity and backtrace information.
