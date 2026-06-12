# Research: sources/cmake/Source/CPack/cmCPackDragNDropGenerator.h

## Purpose
This header declares the macOS Drag-and-Drop CPack generator and the resource-encoding helpers it needs to construct `.dmg` images with optional license resources.

## Important APIs/Data Structures
- `cmCPackDragNDropGenerator` derives from `cmCPackGenerator`.
- Core protected overrides are `InitializeInternal`, `GetOutputExtension`, `PackageFiles`, and `SupportsComponentInstallation`.
- Helper operations `CopyFile`, `CreateEmptyFile`, `RunCommand`, and `CreateDMG` expose the implementation's reliance on external filesystem and process steps.
- `RezDict`, `RezArray`, and `RezDoc` are compact in-memory representations of Rez resource payloads for `LPic`, `STR#`, `TEXT`, and `RTF ` records.
- Private helpers cover XML serialization and text/resource encoding for license menus and content.
- State fields `slaDirectory` and `singleLicense` capture the two major license-resource modes.

## Control Flow
- The override set implies a generator that keeps the base install/staging flow but fully replaces package emission with DMG-specific logic.
- Component suffix overrides indicate that component packaging changes both filesystem staging names and final DMG filenames.
- The private license helpers show a secondary control path for generating embedded SLA resources after image creation.

## Dependencies
- Inherits generic option, component, and logging behavior from `cmCPackGenerator`.
- Forward-declares `cmGeneratedFileStream` and `cmXMLWriter`, showing that output generation is stream/XML-based rather than script-template-based.
- Uses standard string/vector containers to hold encoded resource data and per-language assets.

## Integration Points
- Intended for factory registration on Apple hosts through the type macro's `CreateGenerator`.
- Integrates with base component metadata and package naming via overridden suffix methods.
- Provides the declaration contract for the `.cxx` file's external command orchestration and Rez XML generation.

## Risks
- The header already exposes a wide surface of private helpers, which signals a nontrivial implementation burden and many DMG-specific failure points.
- `SupportsComponentInstallation()` being overridden to `true` means component staging semantics matter for this generator even when the final format is a disk image, not an installer database.
- Resource structs store raw byte vectors, so encoding mistakes in the implementation would not be caught by the type system.

## Test/Build Signals
- The class will only build where the Apple-specific implementation is compiled, but the header itself is lightweight and mostly dependency-free beyond the base generator.
- The helper and override signatures are a useful regression signal: changes to base-class packaging hooks or XML stream interfaces will surface at compile time.
