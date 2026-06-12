# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-data/targets/c_headers_1.json

## Purpose
This fixture captures the `c_headers_1` static library target fixture in the codemodel v2 target schema. It validates how CMake serializes target identity, source/build directory ownership, source membership, and a dependency surface of 1 entry for a target with 7 source entries.

## Important APIs/Data Structures
The fixture exposes these primary keys: name, id, directorySource, projectName, type, imported, local, abstract, symbolic, isGeneratorProvided, fileSets, sources, interfaceSources, sourceGroups, and 17 more.
`sources` entries describe path patterns plus provenance fields such as `path, isGenerated, fileSetNames, sourceGroupName, compileGroupLanguage, backtraces`.
`compileGroups` encode compile-time state through `language, sourcePaths, includes, frameworks, defines, compileCommandFragments` and are the main place where language-specific usage requirements appear.
`dependencies`, `linkLibraries`, and `compileDependencies` separate graph membership from link-line emission and compile-order influence, which is important for tests that distinguish usage requirements from direct linkage.
`fileSets` are present to verify how header/source file set metadata is serialized alongside ordinary `sources` and `interfaceSources` arrays.

## Control Flow
The object flows from target identity (`name`, `id`, directories, `type`) into source organization (`sources`, `sourceGroups`, `compileGroups`), then into generated outputs (`nameOnDisk`, `artifacts`), and finally into graph edges (`dependencies`, `linkLibraries`, `compileDependencies`, and optional order, object, or install metadata). Backtraces tie most transitions back to the originating CMake command.

## Dependencies
The target records 1 dependency entry. Its external dependencies are expressed as target-id regexes and provenance stacks that point back to ^fileset/CMakeLists\.txt$.

## Integration Points
The target integrates with the surrounding codemodel through its `projectName`, `directorySource`, and dependency ids, and in this fixture it also surfaces install metadata, archive and lto settings, file set serialization, interface-facing usage requirements. That makes it useful as a join point for project membership, per-directory ownership, and downstream consumer behavior.

## Risks
The main risks are install destinations are regex-based and may vary by generator or platform; file-set serialization overlaps with `sources` and `interfaceSources`, so consumers can accidentally double-count headers.

## Test/Build Signals
The fixture acts as a regression signal for target serialization across 1 compile group(s), 1 artifact pattern(s), install metadata, archive or lto metadata. Its backtraces reach ^fileset/CMakeLists\.txt$, so changes in emitted JSON usually trace back to a specific `add_*`, `target_*`, or `install` command rather than to compilation output alone.
