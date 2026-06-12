# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-data/targets/cxx_exe.json

## Purpose
This fixture captures the `cxx_exe` executable target fixture in the codemodel v2 target schema. It validates how CMake serializes target identity, source/build directory ownership, source membership, and a dependency surface of 2 entries for a target with 1 source entry.

## Important APIs/Data Structures
The fixture exposes these primary keys: name, id, directorySource, projectName, type, imported, local, abstract, symbolic, isGeneratorProvided, fileSets, sources, interfaceSources, sourceGroups, and 18 more.
`sources` entries describe path patterns plus provenance fields such as `path, isGenerated, fileSetNames, sourceGroupName, compileGroupLanguage, backtraces`.
`compileGroups` encode compile-time state through `language, sourcePaths, includes, frameworks, defines, precompileHeaders, compileCommandFragments` and are the main place where language-specific usage requirements appear.
`dependencies`, `linkLibraries`, and `compileDependencies` separate graph membership from link-line emission and compile-order influence, which is important for tests that distinguish usage requirements from direct linkage.
`precompileHeaders` inside compile groups capture both the selected header and the backtrace to `target_precompile_headers`, which is the key API under test for the precompiled-header fixtures.

## Control Flow
The object flows from target identity (`name`, `id`, directories, `type`) into source organization (`sources`, `sourceGroups`, `compileGroups`), then into generated outputs (`nameOnDisk`, `artifacts`), and finally into graph edges (`dependencies`, `linkLibraries`, `compileDependencies`, and optional order, object, or install metadata). Backtraces tie most transitions back to the originating CMake command.

## Dependencies
The target records 2 dependency entries, 1 link-library entry, and 1 compile-dependency entry. Its external dependencies are expressed as target-id regexes and provenance stacks that point back to ^cxx/CMakeLists\.txt$.

## Integration Points
The target integrates with the surrounding codemodel through its `projectName`, `directorySource`, and dependency ids, and in this fixture it also surfaces install metadata, debugger working-directory data. That makes it useful as a join point for project membership, per-directory ownership, and downstream consumer behavior.

## Risks
The main risks are install destinations are regex-based and may vary by generator or platform; generated PCH sources and headers can multiply across configs and architectures.

## Test/Build Signals
The fixture acts as a regression signal for target serialization across 1 compile group(s), 2 artifact pattern(s), install metadata, debugger metadata. Its backtraces reach ^CMakeLists\.txt$, ^codemodel-v2\.cmake$, ^cxx/CMakeLists\.txt$, so changes in emitted JSON usually trace back to a specific `add_*`, `target_*`, or `install` command rather than to compilation output alone.
