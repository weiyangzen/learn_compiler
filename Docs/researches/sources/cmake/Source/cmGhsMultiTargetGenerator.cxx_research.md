# Research: sources/cmake/Source/cmGhsMultiTargetGenerator.cxx

## Purpose
Implements per-target GPJ generation for the Green Hills MULTI backend. It translates a `cmGeneratorTarget` into one primary `.gpj` file plus optional subgroup and helper script files, covering target classification, compiler/link flags, include paths, custom commands, build events, and source grouping.

## Important APIs/data structures
- `cmGhsMultiTargetGenerator::Generate()` and `GenerateTarget()`: top-level generation entry points.
- `cmGeneratorTarget`, `cmLocalGhsMultiGenerator`, `cmGlobalGhsMultiGenerator`, `cmMakefile`: core generator state and target metadata.
- `FlagsByLanguage` and `DefinesByLanguage`: per-language caches used to avoid recomputing flags/definitions.
- `GhsMultiGpj::Types TagType`: target classification for emitted GPJ tags.
- Custom command helpers: `WriteBuildEventsHelper`, `WriteCustomCommandsHelper`, `ComputeCustomCommandOrder`, `VisitCustomCommand`.
- Source emission helpers: `WriteSources`, `WriteSourceProperty`, `WriteFileSetProperty`, `WriteObjectLangOverride`.

## Control flow
`Generate()` first classifies the target by CMake target type. Executables become either `[Program]` or `[INTEGRITY Application]`, static libraries become `[Library]`, object libraries become `[Subproject]`, utility targets become `[Custom Target]`, and unsupported shared or module libraries are rejected with a message. `GenerateTarget()` then opens the final GPJ output, stores generator file metadata back onto the target, writes the file header and tag, and for non-custom targets emits target specifics, compiler flags, compile definitions, include directories, link settings, and build events before always writing sources.

Source generation is the densest path. `WriteSources()` collects target source files, assigns them to source groups, normalizes group ordering, and either writes them into the main GPJ or separate subgroup GPJ files depending on `GHS_NO_SOURCE_GROUP_FILE` / `CMAKE_GHS_NO_SOURCE_GROUP_FILE`. For regular groups, it emits each source path, optional object-language overrides, source/file-set include and compile metadata, and explicit object names when needed. For the special `CMake Rules` group, it topo-sorts custom commands by dependency edges, emits shell or batch helper scripts for each command, and writes corresponding GPJ rule stanzas. Custom targets also append pre/post build event rules into this group.

Custom command scripts are built by `WriteCustomCommandsHelper()`, which emits comment echoing, working-directory changes, command invocation lines, Windows `call` handling for `.bat`/`.cmd`, and explicit error checks after every line. `DetermineIfIntegrityApp()` can force or auto-detect the INTEGRITY application tag by target property or by presence of `.int` sources.

## Dependencies
- Generator infrastructure: `cmGeneratorTarget`, `cmLocalGenerator`, `cmGlobalGhsMultiGenerator`, `cmGeneratedFileStream`.
- Source and file-set modeling: `cmSourceFile`, `cmSourceGroup`, `cmGeneratorFileSet`, `cmGeneratorFileSets`.
- Link line and flag computation: `cmLinkLineComputer`, `cmLocalGenerator::GetTargetFlags`, feature/visibility/compile option helpers.
- Custom command execution model: `cmCustomCommand`, `cmCustomCommandGenerator`.
- Utility and path handling: `cmSystemTools`, `cmOutputConverter`, `cmList`, `cmStringAlgorithms`.

## Integration points
- Writes target properties `GENERATOR_FILE_NAME` and `GENERATOR_FILE_NAME_EXT`, which other parts of the generator ecosystem may use for IDE/project references.
- Delegates file headers and link-line computer construction to `cmGlobalGhsMultiGenerator`.
- Consumes target/file-set metadata produced by the broader CMake target model.
- Emits shell/batch scripts into the target support directory; those become part of the generated build graph consumed by Green Hills tools.

## Risks
- Shared and module libraries are explicitly unsupported, so feature growth in upstream target modeling can outpace this backend.
- Custom command ordering uses source-file lookup by declared outputs; incomplete output modeling can break dependency ordering or hide cycles until generation.
- Many paths and flags are serialized as shell text. Quoting issues or platform path conversions can produce subtle generator-specific failures.
- `DetermineIfIntegrityApp()` infers behavior from `.int` extensions, which is convenient but heuristic.
- Source-group subgroup files are heap-allocated and manually closed; the current code closes them, but the ownership style is fragile compared with RAII containers.

## Test/build signals
Useful signals include successful GPJ emission for executables, static libraries, object libraries, and utility targets; rejection of unsupported shared/module libraries; correct emission of build-event scripts on Windows and POSIX; handling of renamed object outputs; cycle detection in custom commands; and INTEGRITY application tagging through property or `.int` source detection.
