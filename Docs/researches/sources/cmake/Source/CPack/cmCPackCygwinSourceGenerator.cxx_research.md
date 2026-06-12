# Research: sources/cmake/Source/CPack/cmCPackCygwinSourceGenerator.cxx

## Purpose
Implements the Cygwin source-package generator, which wraps an archive of the upstream sources together with a patch file and build script.

## Important APIs/Data Structures
- Constructor again fixes bzip2 `paxr` archive settings.
- `InitializeInternal()` disables the top-level directory wrapper.
- `PackageFiles()` first archives the source tree, then copies the configured patch file and build script into the CPack top-level directory, rewrites `files`, `toplevel`, and `packageFileNames[0]`, and archives the outer source package.
- `GetPackagingInstallPrefix()` and `GetOutputExtension()` adapt naming to Cygwin source-package conventions.

## Control Flow
The method performs a two-stage archive build. First it creates `<temp>.tar.bz2` from the staged sources via the archive base. Then it validates/copies the patch and build script, computes `<temp>-<patch>-src.tar.bz2`, resets the file list to the patch, script, and inner source tarball, switches `toplevel` to the outer directory, and archives again.

## Dependencies
Strongly depends on archive-base behavior and generic filesystem helpers for copying and naming. Uses CPack options for patch/build script paths and patch number.

## Integration Points
Consumes `CPACK_CYGWIN_PATCH_FILE`, `CPACK_CYGWIN_BUILD_SCRIPT`, and `CPACK_CYGWIN_PATCH_NUMBER`, plus standard package filename/temp-directory values. Produces the conventional Cygwin source release bundle.

## Risks
This method mutates shared generator state (`files`, `toplevel`, `packageFileNames`) mid-run, so it is fragile if reused unexpectedly. Missing patch/build-script configuration is fatal. The two-stage package shape is tightly coupled to Cygwin distribution conventions.

## Test/Build Signals
High-value tests include missing required options, default patch number behavior, correct inclusion of the inner source tarball, and outer package naming.
