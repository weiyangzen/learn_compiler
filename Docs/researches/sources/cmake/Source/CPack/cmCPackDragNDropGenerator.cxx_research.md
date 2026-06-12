# Research: sources/cmake/Source/CPack/cmCPackDragNDropGenerator.cxx

## Purpose
This file implements CPack's macOS Drag-and-Drop generator, building `.dmg` images from the staged install tree and optionally embedding Finder presentation assets and multilingual SLA/license resources.

## Important APIs/Data Structures
- `cmCPackDragNDropGenerator` overrides initialization, packaging, component handling, and DMG creation helpers.
- `RezDict`, `RezArray`, and `RezDoc` model the old-style resource data needed for SLA embedding through `hdiutil udifrez`.
- `DefaultLpic` and `DefaultMenu` provide fallback license-resource content for the single-license path.
- Helper methods include `RunCommand`, `CopyFile`, `CreateEmptyFile`, `WriteRezXML`, `WriteLicense`, `EncodeLicense`, and `EncodeMenu`.

## Control Flow
- `InitializeInternal` validates presence of `sync`, `hdiutil`, `SetFile`, and `Rez`, then validates SLA directory/language/menu/license inputs when DMG license resources are requested.
- `PackageFiles` chooses monolithic vs component-based DMG emission; component mode deduplicates package names derived from component/group suffixes.
- `CreateDMG` mutates the staging directory by optionally adding `/Applications`, `.VolumeIcon.icns`, `.DS_Store`, and a hidden background image.
- When remount work is needed, `CreateDMG` creates a temporary read-write image, attaches it, mutates mounted contents, detaches it, then converts to the requested read-only output format.
- If a license or SLA directory is configured, the generator builds a plist-like Rez XML document and injects it into the final image with `hdiutil udifrez`.

## Dependencies
- Depends heavily on macOS tools and frameworks: `CoreFoundation`, optionally `CoreServices`, `hdiutil`, `sync`, `SetFile`, `Rez`, and `osascript`.
- Uses `cmXMLWriter`, `cmsysBase64_Encode`, `cmsys::RegularExpression`, `cmList`, and `cmSystemTools` for XML generation, encoding, parsing, and file/process work.
- Reads base-class component metadata to derive package grouping and file naming.

## Integration Points
- Extends the base generator's component grouping by mapping components or groups to distinct DMG filenames.
- Uses `CPACK_*` options extensively for volume name, image format, filesystem, icons, background, Finder layout, SLA language files, and license behavior.
- Produces final package names directly in `packageFileNames`, so the base class later copies/checksums the DMGs like any other generator.

## Risks
- The implementation mutates the staging tree in place by adding symlinks and hidden support files, so repeated runs depend on cleanup performed by the base class.
- Mount-point parsing relies on a regex over `hdiutil attach` output; format changes in that command would break remount customization.
- License resource generation rejects lines or tokens over 255 characters, making some legal text inputs invalid unless manually wrapped.
- SLA embedding mixes old and new behaviors (`singleLicense`, `slaDirectory`, `CPACK_DMG_SLA_USE_RESOURCE_FILE_LICENSE`), so configuration combinations are easy to misread.

## Test/Build Signals
- Build-time signals include Apple-only framework headers and the optional `HAVE_CoreServices` branch for language-region conversion.
- Runtime validation is strong: missing commands, missing menu/license files, failed mount/detach/convert commands, and bad language identifiers all produce explicit errors.
- Successful runs should leave observable intermediate artifacts such as `temp.dmg` and `sla.xml` under `CPACK_TOPLEVEL_DIRECTORY`.
