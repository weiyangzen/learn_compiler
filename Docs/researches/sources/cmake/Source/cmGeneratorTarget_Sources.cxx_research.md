# Research: sources/cmake/Source/cmGeneratorTarget_Sources.cxx

## Purpose

This file resolves the target's effective source list and classifies each resulting `cmSourceFile`. It combines direct sources, interface sources, object-library object expansions, and file-set sources, then assigns each file a `SourceKind` used later by generators and language-specific build logic.

## Important APIs And Data Structures

- `GetSourceFilePaths`: expands all source-contributing properties to absolute paths with backtraces.
- `GetSourceFiles`, `GetSourceFilesWithoutObjectLibraries`: return resolved source-file objects, optionally excluding object-library sourced entries.
- `GetKindedSources` and `ComputeKindedSources`: lazily compute and cache per-config `KindedSources`.
- `GetAllConfigSources` and `GetAllConfigCompileLanguages`: aggregate across all generator configurations.
- Internal helpers include `AddObjectEntries`, `AddFileSetEntries`, and `processSources`.

## Control Flow

`GetSourceFilePaths` evaluates the target's own `SOURCES`, then appends transitive `INTERFACE_SOURCES`, object-library `TARGET_OBJECTS` expansions, local file-set sources, and interface file-set sources. `processSources` resolves each path through `cmSourceFile`, emits CMP0115 warnings from path resolution, errors on unresolved or relative interface source paths, deduplicates by absolute path, and marks whether any source contribution was context-sensitive. Duplicate file-set membership is checked against CMP0211.

`ComputeKindedSources` then walks the resolved path list once, recreates `cmSourceFile` objects, and classifies each by custom command, file-set type, unity batching, header-only flags, external-object status, detected language, and filename extension. Special handling exists for Rust main crate roots, object-library restrictions, and module-definition or IDL files that are illegal in object libraries.

## Dependencies

The file depends on `cmEvaluatedTargetProperty`, `cmGeneratorExpression`, `cmGeneratorExpressionDAGChecker`, `cmGeneratorFileSet`, `cmGeneratorFileSets`, `cmSourceFile`, `cmSourceGroup`, `cmPolicies`, `cmsys::RegularExpression`, and `cmSystemTools`.

## Integration Points

- Reads `SourceEntries` and file-set metadata attached to `cmGeneratorTarget`.
- Source-kind results are consumed by later object mapping, compiler selection, manifest generation, and language support logic.
- File-set handling ties into header verification and C++20 module support implemented in other units.

## Risks

- Context-sensitive source expressions complicate caching and can make per-config source lists diverge.
- Relative interface sources and illegal object-library source kinds escalate to fatal generate-time errors.
- File-set duplication rules depend on file-set attributes and CMP0211, so policy changes can alter behavior.

## Test/Build Signals

- `CMAKE_DEBUG_TARGET_PROPERTIES=SOURCES` enables logging of used sources.
- Important regression cases include context-dependent `SOURCES`, interface-source absolute-path enforcement, duplicate file-set membership, Rust main crate root selection, unity-batched source classification, and object-library rejection of `.def` or `.idl` inputs.
- `GetAllConfigCompileLanguages()` exposes a compact signal for cross-config language aggregation.
