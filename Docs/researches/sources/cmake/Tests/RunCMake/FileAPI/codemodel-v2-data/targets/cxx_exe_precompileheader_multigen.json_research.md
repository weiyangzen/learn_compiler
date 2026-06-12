# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-data/targets/cxx_exe_precompileheader_multigen.json

## Purpose
This fixture is a fragment target fixture that focuses on precompiled-header source and compile-group expansion. It isolates a narrow slice of the target schema so the File API test can assert special-case fields without repeating a full target object.

## Important APIs/Data Structures
The fixture exposes these primary keys: compileGroups, sources, interfaceSources, sourceGroups.
`sources` entries describe path patterns plus provenance fields such as `path, isGenerated, fileSetNames, sourceGroupName, compileGroupLanguage, backtraces`.
`compileGroups` encode compile-time state through `language, sourcePaths, includes, frameworks, defines, precompileHeaders, compileCommandFragments` and are the main place where language-specific usage requirements appear.
`precompileHeaders` inside compile groups capture both the selected header and the backtrace to `target_precompile_headers`, which is the key API under test for the precompiled-header fixtures.

## Control Flow
The flow starts with generated or ordinary source paths, groups them into user-facing `sourceGroups`, and then expands them into one or more `compileGroups`. The multiple-group variants in this set demonstrate how precompiled-header support can duplicate or fan out source records across architectures or multi-config outputs.

## Dependencies
This fragment depends on a corresponding full target fixture to supply identity and graph context. Within its narrow scope it still references upstream CMake command sites via backtraces from ^cxx/CMakeLists\.txt$.

## Integration Points
These precompiled-header fragments integrate with the main `cxx_exe`-style target fixtures by specializing only the source and compile-group slices. They are especially important to generators that need to merge ordinary translation units with generated PCH sources and header artifacts.

## Risks
Precompiled-header support is prone to duplication and generator variance. These fixtures deliberately allow repeated generated source patterns and per-config or per-architecture fan-out, so consumers that deduplicate too aggressively can lose important distinctions.

## Test/Build Signals
This fixture is a focused regression signal for a narrow codemodel field set, with provenance back to ^cxx/CMakeLists\.txt$. Failures would indicate that the emitter changed the shape or normalization of these specialized fields rather than the whole target schema.
