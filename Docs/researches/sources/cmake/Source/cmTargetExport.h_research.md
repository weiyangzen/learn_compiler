# Research: sources/cmake/Source/cmTargetExport.h

## Purpose
Declares the data bundle used when a target participates in an export set. It ties a target to the install generators responsible for each artifact class.

## Important APIs/Data Structures
`cmTargetExport` is a plain struct with `TargetName`, `Target`, artifact-specific generator pointers (`ArchiveGenerator`, `RuntimeGenerator`, `LibraryGenerator`, `ObjectsGenerator`, `FrameworkGenerator`, `BundleGenerator`), header/file-set generator storage, `CxxModuleBmiGenerator`, `NamelinkOnly`, and `XcFrameworkLocation`.

## Control Flow
There is no logic here; consumers populate the struct and later inspect the installed-artifact generators relevant to export-file generation.

## Dependencies
It depends on forward declarations for generator/install classes and `std::map<std::string, cmInstallFileSetGenerator*>` for file-set export handlers.

## Integration Points
`cmTarget` uses this type when storing install include directory entries keyed by export membership. Export/install generation code uses the struct as a per-target manifest of install artifacts.

## Risks
Because the struct is pointer-heavy and has no ownership semantics, lifetime coordination is external. Missing initialization of one pointer field could silently omit an artifact from export handling.

## Test/Build Signals
Build success relies on consistent declarations across install/export generator code. Runtime confidence comes from export/install tests that cover multiple artifact categories and file-set exports.
