# Research: sources/cmake/Source/CPack/cmCPackFreeBSDGenerator.cxx

## Purpose
This file implements the FreeBSD `pkg(8)` generator. It converts the staged install tree into a `.pkg` archive with a generated `+MANIFEST` file and libpkg-driven package creation.

## Important APIs/Data Structures
- `cmCPackFreeBSDGenerator` derives from `cmCPackArchiveGenerator` but overrides initialization and packaging with libpkg-specific behavior.
- `PkgCreate` is a small RAII wrapper around `pkg_create_new`, `pkg_create_*` setters, and `pkg_create`.
- `ManifestKey`, `ManifestKeyValue`, `ManifestKeyListValue`, and `ManifestKeyDepsValue` model UCL manifest emission.
- `EscapeQuotes` centralizes manifest string escaping.

## Control Flow
- `InitializeInternal` forces a FreeBSD-style install prefix of `/usr/local` and disables inclusion of an extra top-level directory.
- `PackageFiles` runs `Internal/CPack/CPackFreeBSD.cmake`, filters staged entries down to regular files, writes `+MANIFEST`, and branches into component packaging if needed.
- In the non-component path it normalizes the package filename, initializes libpkg, invokes `pkg_create`, then post-processes broken tag suffixes and optional renaming to `CPACK_PACKAGE_FILE_NAME`.
- `write_manifest_fields` and `write_manifest_files` serialize package metadata and file lists into UCL-like output.

## Dependencies
- Requires `<pkg.h>` and a working libpkg runtime.
- Uses `cmArchiveWrite` only through the archive-generator base type; actual final package creation is delegated to libpkg.
- Uses `cmGeneratedFileStream`, `cmList`, `cmSystemTools`, and `cmWorkingDirectory` for manifest generation and staging-tree handling.

## Integration Points
- Relies on `Internal/CPack/CPackFreeBSD.cmake` to populate `CPACK_FREEBSD_*` variables consumed by manifest generation.
- Reuses the base/component archive-generator machinery for component grouping decisions.
- Integrates with libpkg naming conventions, then maps those back onto CPack's `packageFileNames` expectations.

## Risks
- Missing license metadata triggers `SetFatalErrorOccurred`, so packaging validity depends on `CPACK_FREEBSD_PACKAGE_LICENSE`.
- `ignore_file` excludes anything that is not a regular file; if directories, symlinks, or other filesystem objects matter semantically, manifest/file coverage may be surprising.
- Filename normalization includes compatibility hacks for libpkg's tag-suffixed output naming, which suggests historical instability in produced paths.
- The manifest writer trusts many `CPACK_FREEBSD_*` values verbatim; malformed values will survive into the package metadata layer.

## Test/Build Signals
- Build-time signals include `ENABLE_BUILD_FREEBSD_PKG`, `<pkg.h>`, and libpkg linkage.
- Runtime validation is explicit for module-script failures, libpkg initialization failures, and `pkg_create` failures.
- Generated artifacts include `+MANIFEST` and the final `.pkg`, giving useful inspection points when debugging.
