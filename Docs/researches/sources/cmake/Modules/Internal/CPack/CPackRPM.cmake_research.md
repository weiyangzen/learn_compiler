# Research: sources/cmake/Modules/Internal/CPack/CPackRPM.cmake

## Purpose
This is CPack’s internal RPM generator. It builds RPM metadata and file lists, prepares relocations and scripts, optionally generates debuginfo/source packages, writes or configures spec files, invokes `rpmbuild`, and normalizes the resulting RPM filenames.

## Important APIs/Data Structures
- Key helpers: `set_spec_script_if_enabled`, `set_spec_scripts`, `make_rpm_spec_path`, `get_file_permissions`, `get_unix_permissions_octal_notation`, `cpack_rpm_prepare_relocation_paths`, `cpack_rpm_prepare_content_list`, `cpack_rpm_symlink_*`, `cpack_rpm_prepare_install_files`, `cpack_rpm_debugsymbol_check`, `cpack_rpm_variable_fallback`, `cpack_rpm_generate_package`.
- Major variables: `CPACK_RPM_*`, `CPACK_RPM_PACKAGE_*`, `RPMBUILD_EXECUTABLE`, `CPACK_RPM_BINARY_SPECFILE`, `GEN_CPACK_OUTPUT_FILES`.
- External tools: `rpmbuild`, `objdump`, `debugedit`, and various CMake `-E` helpers.

## Control Flow
After defining many helper functions, the file rejects direct use outside internal CPack execution and non-UNIX hosts. The main `cpack_rpm_generate_package` function resolves metadata and package naming, prepares relocatable paths and install file lists, optionally scans debug info and sources, computes default ownership/permission macros, and writes either generated or user-templated spec files. It then runs `rpmbuild` for binary or source package modes, reads logs on debug/failure, collects generated RPMs from the rpmbuild tree, and optionally renames outputs to match requested file naming conventions before exporting `GEN_CPACK_OUTPUT_FILES`.

## Dependencies
- UNIX host plus RPM toolchain, especially `rpmbuild`, and for debuginfo flows `objdump` and `debugedit`.
- A staged installation tree and extensive `CPACK_RPM_*` metadata.
- Component packaging and relocation settings affect many branches.

## Integration Points
- Internal backend for CPack’s RPM generator.
- Consumes the staged install tree, emits spec files under the rpmbuild topdir, and returns produced `.rpm` paths to the CPack pipeline.

## Risks
- The generator is large and stateful, with many interactions between component packaging, debuginfo, relocations, user-provided spec files, and filename overrides.
- Missing toolchain utilities produce fatal errors deep in the flow.
- Spec-file generation must track RPM macro behavior changes; the file already contains compatibility workarounds for newer RPM versions.

## Test/Build Signals
- Success produces `GEN_CPACK_OUTPUT_FILES` pointing at generated RPMs.
- Debug output references `rpmbuild*.err` and `rpmbuild*.out` logs, which are the main troubleshooting artifacts.
- Fatal signals include missing `rpmbuild`, invalid compression or metadata settings, debuginfo tool absence, or `RPM package was not generated!`.
