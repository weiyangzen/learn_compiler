# Research: sources/cmake/Source/cmExtraCodeBlocksGenerator.cxx

## Purpose
Implements the deprecated CodeBlocks extra generator that writes `.cbp` project files mirroring a CMake makefile/ninja build.

## Important APIs/Data Structures
- `GetFactory` registers supported base generators.
- `Generate`, `CreateProjectFile`, and `CreateNewProjectFile` drive per-project `.cbp` emission.
- Local `Tree` builds a virtual-folder hierarchy for CMake list files.
- `AppendTarget` writes CodeBlocks build-target entries and compile/include metadata.
- `GetCBCompilerId`, `GetCBTargetType`, and `BuildMakeCommand` map CMake state into CodeBlocks-specific representations.
- `CbpUnit` records target ownership for a source file.

## Control Flow
`Generate` iterates the global project map and emits one CodeBlocks project per CMake project. `CreateNewProjectFile` first gathers CMake list files into a `Tree` for the “CMake Files” virtual folder, then writes build targets for aggregate, global, utility, and library/executable targets. After target emission it scans project sources, records per-file owning targets, heuristically adds matching headers for C-like implementation files, and writes one `<Unit>` entry per file. `AppendTarget` customizes output path, working directory, target type, compile definitions, include directories, and build/clean commands for each buildable target.

## Dependencies
- `cmGeneratedFileStream` and `cmXMLWriter` for XML output.
- `cmGlobalGenerator`, `cmLocalGenerator`, `cmGeneratorTarget`, and `cmSourceFile`.
- `cmSystemTools`, `cmake`, and target/property APIs for compiler identification and file classification.

## Integration Points
This generator sits on top of the shared extra-generator base class and relies entirely on already-generated build files. It reads project maps and target properties from the normal CMake generation graph but does not participate in build generation itself.

## Risks
- The generator is deprecated and carries multiple project-format assumptions that may lag behind modern CodeBlocks behavior.
- Header inference is heuristic and based on sibling file existence, so project file contents may be incomplete or overly broad.
- Command-line quoting differs per primary generator and contains historical issue-specific behavior; regressions are easy on Windows paths.
- `sessionFilename` is computed but unused, suggesting stale behavior or incomplete session-layout generation.

## Test/Build Signals
Relevant signals include tests for `.cbp` creation under Ninja/Unix Makefiles/NMake/MinGW, correct compiler-id mapping, handling of object libraries, exclusion of external files, and presence of inferred headers/CMake virtual folders.
