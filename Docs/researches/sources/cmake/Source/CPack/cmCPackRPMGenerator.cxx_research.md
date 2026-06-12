# Research: sources/cmake/Source/CPack/cmCPackRPMGenerator.cxx

## Purpose
Implements the RPM backend while intentionally delegating most format-specific work to `Internal/CPack/CPackRPM.cmake`. The C++ layer manages naming, packaging-mode branching, component grouping rules, debuginfo packaging policy, and script variable setup.

## Important APIs/Data Structures
- `InitializeInternal()` normalizes RPM-specific defaults like `/usr`, `CPACK_SET_DESTDIR`, and package-name sanitization.
- `PackageFiles()` dispatches among monolithic, all-in-one component, and per-group/per-component packaging modes.
- `PackageComponents()` handles the complex component packaging matrix, including `CPACK_RPM_MAIN_COMPONENT` and debuginfo rules.
- `PackageComponentsAllInOne()` produces a single RPM run from the current staging tree.
- `PackageOnePack()` configures per-pack temporary/output names and invokes `CPackRPM.cmake`.
- `GetSanitizedDirOrFileName()` adds extra colon sanitization via MD5 for partial names.
- `GetComponentInstallSuffix()` and `GetComponentInstallDirNameSuffix()` map components to shared package directory suffixes.
- `AddGeneratedPackageNames()` rebuilds `packageFileNames` from `GEN_CPACK_OUTPUT_FILES`.

## Control Flow
`PackageFiles()` checks whether component installation is active. For monolithic and all-in-one cases it funnels into `PackageComponentsAllInOne()`. Otherwise it calls `PackageComponents()` with group flattening determined by `componentPackageMethod`.

`PackageComponents()` is the key decision tree. It clears previous outputs, inspects debuginfo settings, optionally auto-enables `CPACK_RPM_DEBUGINFO_PACKAGE`, handles the special "main component last" logic, loops through groups and orphan components or all components, and calls `PackageOnePack()` for each logical RPM. After successful script execution it imports the generated filenames.

`PackageOnePack()` rewrites temporary directory/output-related options for the specific package, sets RPM component-identifying variables, and delegates actual RPM creation to `CPackRPM.cmake`.

## Dependencies
- CPack base generator/component model.
- `cmSystemTools`, `cmStringAlgorithms`, `cmValue`, and `cmsys::String` utilities.
- `cmCryptoHash` for colon-containing name hashing.
- External packaging logic in `Internal/CPack/CPackRPM.cmake`.

## Integration Points
- Reads many RPM-specific variables such as `CPACK_RPM_COMPONENT_INSTALL`, `CPACK_RPM_MAIN_COMPONENT`, and the various debuginfo toggles.
- Publishes script-facing variables like `CPACK_RPM_PACKAGE_COMPONENT`, `_PART_NAME`, and `_PART_PATH`.
- Participates in CPack component packaging semantics by translating component/group relationships into per-RPM staging directories and filenames.

## Risks
- The packaging matrix is branch-heavy and easy to regress, especially around debuginfo and main-component ordering.
- The script interface is tightly coupled; missing or renamed script variables would break packaging late.
- Name sanitization differences between directory names and file suffixes can cause subtle collisions or output surprises.
- Auto-toggling debuginfo options changes behavior implicitly, which can make failures configuration-dependent.

## Test/Build Signals
Useful signals are generated output names, correct component-to-RPM grouping, debuginfo package behavior, and successful `CPackRPM.cmake` execution in all packaging modes. Tests should exercise `CPACK_RPM_MAIN_COMPONENT`, group ignoring, single-package debuginfo, and names containing spaces or colons.
