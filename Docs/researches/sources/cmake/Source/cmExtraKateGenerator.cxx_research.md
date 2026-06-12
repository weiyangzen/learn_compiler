# Research: sources/cmake/Source/cmExtraKateGenerator.cxx

## Purpose
Implements the deprecated Kate extra generator that writes a `.kateproject` description and a companion dummy file for discovery/opening.

## Important APIs/Data Structures
- `Generate` computes project naming and whether the primary generator is Ninja-based.
- `CreateKateProjectFile` and `CreateDummyKateProjectFile` emit the two output files.
- `WriteTargets` and `AppendTarget` serialize build-target commands.
- `GenerateFilesString` chooses between VCS-backed file discovery and explicit file lists.
- `GenerateProjectName` and `GetPathBasename` normalize naming.
- Mutable members `ProjectName` and `UseNinja` shape all emitted commands.

## Control Flow
Generation uses the first local generator as the workspace root, computes a project name from project/build-type/binary-dir basename, and writes a JSON-like Kate project file. File enumeration prefers VCS markers (`.git`, `.svn`, `.hg`, `.fslckout`) unless forced into list mode, otherwise it gathers list files and non-generated source files from all local generators. Build targets include aggregate, clean, install, per-target, and per-object-file rules; Ninja multi-config projects emit config-specific `build-<config>.ninja` references.

## Dependencies
- `cmCMakePath` for walking parent directories during VCS detection.
- `cmGeneratedFileStream`, `cmGlobalGenerator`, `cmLocalGenerator`, and `cmGeneratorTarget`.
- `cmSystemTools`, `cmSourceFile`, and makefile configuration APIs.

## Integration Points
The generator layers on top of the shared extra-generator framework and primarily consumes project maps, target lists, configuration lists, and source-file inventories from the existing build graph.

## Risks
- Output is hand-written JSON text rather than structured serialization, so quoting/escaping issues are possible.
- `AppendTarget` uses a static separator state, which assumes a single linear call pattern during one file emission.
- VCS auto-detection can hide explicit file lists, which is efficient but makes project contents depend on repository layout rather than only on CMake inputs.

## Test/Build Signals
Relevant tests include Ninja vs Makefiles vs Ninja Multi-Config command emission, VCS mode selection, dummy-file creation, and enumeration of generated target/object-file entries.
