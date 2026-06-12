# Research: sources/cmake/Source/CPack/cmCPackNSISGenerator.cxx

## Purpose
Implements the Windows NSIS backend for CPack. The file turns CPack's staged install tree plus component metadata into an `.nsi` script, configures NSIS UI options, and invokes `makensis` to emit the final `.exe` installer.

## Important APIs/Data Structures
- `cmCPackNSISGenerator::PackageFiles()` is the main packaging entry point.
- `InitializeInternal()` discovers `makensis`, validates its version, and seeds NSIS-related options.
- `CreateComponentDescription`, `CreateComponentGroupDescription`, `CreateSelectionDependenciesDescription`, and `CreateDeselectionDependenciesDescription` synthesize NSIS sections and dependency-selection macros from `Components`, `ComponentGroups`, and `InstallationTypes`.
- `CreateMenuLinks()` writes installer/uninstaller start-menu script fragments.
- `GetListOfSubdirectories()` walks the staged tree with `cmsys::Directory` to generate uninstall directory cleanup logic.
- `CustomComponentInstallDirectory()` and `TranslateNewlines()` normalize component-specific install roots and text embedded into NSIS script literals.

## Control Flow
`PackageFiles()` first resolves NSIS template inputs, then derives uninstall file and directory commands from `this->files` and the staged tree. It maps many `CPACK_NSIS_*` and generic CPack variables into concrete NSIS definitions for icons, bitmaps, finish-page actions, branding, CRC, license page, and command-line arguments. For component installs it builds installation types, group/component sections, selection variables, download flags, and MUI description macros. It then configures `NSIS.InstallOptions.ini` and `project.nsi`, executes `makensis`, and persists the command output to `NSISOutput.log` on failure.

`InitializeInternal()` rejects `CPACK_INCLUDE_TOPLEVEL_DIRECTORY`, probes Windows registry keys and PATH for NSIS, runs `makensis -VERSION`, checks the parsed version against required capabilities, and populates default NSIS options before deferring to the base generator initialization path.

## Dependencies
- CPack base infrastructure: `cmCPackGenerator`, component/group models, logging, templating, and option accessors.
- Filesystem/process helpers: `cmSystemTools`, `cmsys::Directory`, `cmGeneratedFileStream`.
- Parsing utilities: `cmsys::RegularExpression`, `cmList`, `cmStringAlgorithms`.
- External tool dependency: NSIS `makensis`.

## Integration Points
- Consumes generic CPack options such as `CPACK_TOPLEVEL_DIRECTORY`, `CPACK_RESOURCE_FILE_LICENSE`, `CPACK_PACKAGE_ICON`, `CPACK_DOWNLOAD_SITE`, and component metadata filled earlier in the packaging pipeline.
- Produces configured NSIS templates and a final executable installer placed through the standard `packageFileNames` flow in the base class.
- Interacts with NSIS templates like `NSIS.template.in` and `NSIS.InstallOptions.ini.in`, so template variable names are part of the effective contract.

## Risks
- The implementation is option-heavy; incorrect or partially configured `CPACK_NSIS_*` state can silently alter generated installer behavior.
- Uninstall logic is synthesized from staged files/directories, so path normalization bugs would directly affect removal behavior.
- Component dependency handling recursively emits script fragments; unexpected cycles or malformed metadata would stress this path.
- The generator depends on exact NSIS capabilities and version parsing, which makes toolchain drift a real failure mode.

## Test/Build Signals
Build success depends on NSIS headers/libraries not being needed, but the runtime tool `makensis` must be installed and version-compatible. Failure modes are surfaced through `NSISOutput.log`, CPack verbose/debug logging, and generated `.nsi` output. Useful signals are component-installer smoke tests, uninstall verification, and option-matrix coverage around branding, icons, download components, and custom install roots.
