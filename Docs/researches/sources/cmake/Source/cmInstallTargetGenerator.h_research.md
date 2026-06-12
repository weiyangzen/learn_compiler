# Research: sources/cmake/Source/cmInstallTargetGenerator.h

## Purpose
Declares the install generator for target artifacts and the data model used to describe which files should be copied and how they should be post-processed.

## Important APIs/Data Structures
- `NamelinkModeType` controls whether a rule installs only the namelink, skips it, or installs everything.
- `NameType` selects which target filename flavor to compute: normal, import library, soname, real name, or real import library.
- `Files` is the core transport structure for file mappings, directory prefixes, rename/tweak flags, source-permission usage, and install type.
- Public APIs include `GetInstallFilename`, `GetInstallObjectNames`, `GetFiles`, `GetDestination`, `Compute`, and target/import-library accessors.

## Control Flow
The class follows the standard `cmInstallGenerator` lifecycle but exposes more helpers than most generators because target install logic splits into file discovery, filename selection, and post-copy fixups.

## Dependencies
Depends on `cmInstallGenerator`, `cmDiagnosticContext`, `cmInstallType`, and forward-declares `cmGeneratorTarget`.

## Integration Points
This declaration is the contract used by higher-level install command parsing to create target install rules and by lower-level script generation to inspect artifact mappings.

## Risks
The public API exposes many target/file subtleties, so callers can misuse namelink or import-library modes if they do not respect target type. Ownership of `Target` remains external.

## Test/Build Signals
The header points directly to the major test axes: filename flavor selection, object-name enumeration, `Files` mapping correctness, and helper-based post-processing.
