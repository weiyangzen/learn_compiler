# Research: sources/cmake/Source/cmGeneratorFileSet.cxx

## Purpose
`cmGeneratorFileSet.cxx` implements the generator-time adapter around a `cmFileSet`. It evaluates generator expressions embedded in file-set properties, normalizes and validates directory/file membership, exposes compile/include metadata with backtraces, and produces property-entry objects that higher-level target code can evaluate lazily.

## Important APIs/Data Structures
- `cmGeneratorFileSet::cmGeneratorFileSet(...)` precompiles property-entry wrappers for include directories, interface include directories, compile options, interface compile options, compile definitions, and interface compile definitions.
- `GetIncludeDirectories`, `GetInterfaceIncludeDirectories`, `GetCompileOptions`, `GetInterfaceCompileOptions`, `GetCompileDefinitions`, and `GetInterfaceCompileDefinitions` evaluate target-property entries in a `cm::GenEx::Context` and cache results by `(config, language)`.
- `CompileFileEntries()` and `CompileDirectoryEntries()` lazily parse raw file-set entry strings into `cmCompiledGeneratorExpression` objects.
- `GetDirectories(...)` returns evaluated base directories plus a context-sensitivity flag.
- `GetFiles(...)` returns a map from relative subdirectory to concrete files plus a context-sensitivity flag.
- `GetSources(...)` wraps file entries in custom `FileSetPropertyEntry` instances so later property evaluation can lazily materialize file lists.
- Internal helper types/functions:
  - `FileSetPropertyEntry` subclasses `cm::TargetPropertyEntry` and delegates evaluation back to the owning `cmGeneratorFileSet`.
  - `CreatePropertyGeneratorExpressions(...)` converts raw `cmBTStringRange` entries into property-entry objects.
  - `ProcessOptions(...)` deduplicates evaluated option/definition values and expands `SHELL:` options into shell-tokenized fragments.
  - `ProcessIncludes(...)` normalizes slash style, enforces absolute paths, deduplicates includes, and reports fatal errors for relative include directories.
- Core member caches:
  - `CompiledDirectoryEntries` and `CompiledFileEntries`,
  - six `ConfigAndLanguageToBTStrings` caches for evaluated includes/options/definitions.

## Control Flow
- Construction captures the source `cmFileSet` and eagerly converts property-entry ranges into `cm::TargetPropertyEntry` objects, but does not evaluate them yet.
- Metadata accessors like `GetName`, `GetType`, `GetVisibility`, `IsForSelf`, `IsForInterface`, `CanBeIncluded`, and `GetProperty` delegate directly to the underlying `cmFileSet`.
- Each evaluated-property getter follows the same pattern:
  - check the `(config, language)` cache,
  - create `cm::GenEx::Context` and a `cmGeneratorExpressionDAGChecker`,
  - call `cm::EvaluateTargetPropertyEntries(...)`,
  - post-process the result (`ProcessIncludes` or `ProcessOptions`),
  - store and return the cached vector.
- `CompileFileEntries` and `CompileDirectoryEntries` are lazy. They split each raw list element via `cmList`, parse each resulting expression through `cmGeneratorExpression`, and store the compiled forms. File entries also suppress duplicate source expressions with a local `unordered_set`.
- `EvaluateDirectoryEntries` evaluates each compiled base-directory expression, converts relative directories to source-directory rooted paths, caches collapsed paths and file IDs, and rejects base directories that are subdirectories of one another unless they resolve to the same file identity.
- `EvaluateFileEntry` evaluates one compiled file expression, normalizes relative paths against the current source directory, finds which base directory contains the file, computes the relative directory key, and errors if the file is outside all declared base directories.
- `GetSources` first computes evaluated directories, then creates one `FileSetPropertyEntry` per compiled file expression. Each entry later re-runs `EvaluateFileEntry` against the captured base directories when its `Evaluate(...)` method is called.
- `GetFiles` is the eager version: it evaluates all file entries immediately and aggregates them into the returned map. Context sensitivity is derived from both directory and file compiled expressions.

## Dependencies
- Direct dependencies include `cmFileSet`, `cmGeneratorTarget`, `cmLocalGenerator`, `cmMakefile`, `cmGenExContext`, `cmGeneratorExpression`, `cmGeneratorExpressionDAGChecker`, `cmEvaluatedTargetProperty`, `cmTargetPropertyEntry`, `cmList`, `cmSystemTools`, and `cmake`.
- Uses `cmListFileBacktrace` transitively through `BT<std::string>` and `TargetPropertyEntry` objects to preserve diagnostics provenance.
- File normalization and validation rely heavily on `cmSystemTools` helpers such as `FileIsFullPath`, `CollapseFullPath`, `GetFileId`, `IsSubDirectory`, and `RelativePath`.
- `ProcessOptions` and `ProcessIncludes` depend on the shape of `cm::EvaluatedTargetPropertyEntries` produced by generator-expression evaluation.

## Integration Points
- This class is the per-file-set engine used by `cmGeneratorFileSets`, which aggregates multiple instances and queries them for sources, properties, and source-to-file-set mappings.
- The custom `FileSetPropertyEntry` ties file sets into the broader target property evaluation machinery, allowing file-set source lists to behave like other lazily evaluated target properties.
- Generator-expression compilation here feeds directly into the parser/evaluator subsystem; every file or directory entry can contain context-dependent expressions.
- Fatal diagnostics are emitted through the owning local generator or `cmake` instance, so this implementation directly affects configure/generate-time user-facing errors for invalid file sets.

## Risks
- `CompileFileEntries` deduplicates by raw expression string, so repeated entries with identical text but distinct backtraces collapse into one compiled expression and may lose per-origin granularity.
- `EvaluateDirectoryEntries` returns an empty vector immediately on the first overlapping-base-dir error, which can suppress subsequent issues in the same file set.
- `EvaluateFileEntry` performs a linear scan over base directories for every file. Large file sets with many directories may pay noticeable generation cost.
- The absolute-path requirement for include directories is strict and enforced after generator-expression evaluation, so context-dependent relative results become fatal late in generation.
- `FileSetPropertyEntry` stores a reference to a compiled expression owned by the parent `cmGeneratorFileSet`; lifetime assumptions are safe only while the parent outlives all emitted property entries.

## Test/Build Signals
- Strong behavioral signals in this file include:
  - fatal errors for relative include directories,
  - fatal errors when base directories are nested,
  - fatal errors when files fall outside all base directories,
  - `SHELL:` option splitting in compile options but not compile definitions,
  - cache hits by repeated `(config, language)` queries,
  - context-sensitivity propagation from compiled generator expressions into returned property entries.
- There are no tests defined here, but targeted integration coverage should exercise both eager file enumeration (`GetFiles`) and lazy source evaluation (`GetSources` with `FileSetPropertyEntry::Evaluate`).
