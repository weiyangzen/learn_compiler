# Research: sources/cmake/Source/CPack/cmCPackDebGenerator.cxx

## Purpose
This implementation provides CPack's Debian package backend. It translates staged install trees and Debian-specific `GEN_CPACK_*` metadata into one or more `.deb` archives, including optional debug-symbol `ddeb` outputs and component/group splits.

## Important APIs/Data Structures
- `cmCPackDebGenerator` extends `cmCPackGenerator` and overrides `InitializeInternal`, `PackageFiles`, component suffix helpers, and `SupportsComponentInstallation`.
- The anonymous-namespace `DebGenerator` is the real archive builder. Its constructor normalizes compression, archive format, thread count, and control metadata.
- `controlValues` is assembled from `GEN_CPACK_DEBIAN_*` options and becomes the `control` file content.
- `packageFiles` stores the staged filesystem entries that are fed into `data.tar.*` and used to compute `Installed-Size` and `md5sums`.

## Control Flow
- `InitializeInternal` forces Debian-style staging by defaulting `CPACK_PACKAGING_INSTALL_PREFIX` to `/usr` and internally turning on `CPACK_SET_DESTDIR`.
- `PackageFiles` chooses monolithic, per-group, or per-component packaging based on the inherited component grouping mode.
- `PackageOnePack` and `PackageComponentsAllInOne` rewrite temporary/output options, run `Internal/CPack/CPackDeb.cmake`, then call `createDebPackages`.
- `createDebPackages` discovers staged files, builds the main `.deb` via `createDeb`, and optionally emits a debug-symbol package via `createDbgsymDDeb`.
- `DebGenerator::generate` creates `debian-binary`, `control`, `data.tar.*`, `md5sums`, `control.tar.*`, then combines them into a BSD `ar` archive.

## Dependencies
- Uses `cmArchiveWrite` for tar members and the final `arbsd` container.
- Uses `cmCryptoHash` for per-file MD5sums.
- Uses `cmsys::Glob`, `cmSystemTools`, `cmGeneratedFileStream`, and `cmList` for staged-tree discovery, file IO, and option parsing.
- Depends on `Internal/CPack/CPackDeb.cmake` to synthesize the `GEN_CPACK_*` variables consumed here.

## Integration Points
- Consumes the base generator's staging tree, component maps, `packageFileNames`, and `componentPackageMethod`.
- Produces output filenames through `GEN_CPACK_OUTPUT_FILE_NAME` and `GEN_CPACK_DBGSYM_OUTPUT_FILE_NAME`, then appends them back into the base class `packageFileNames`.
- Exposes component-aware install suffix logic so the base install pass stages each component/group into the directory layout Debian packaging expects.

## Risks
- Invalid compression names, thread counts, compression levels, or `Multi-Arch` values fail packaging after option processing has already begun.
- `createDebPackages` assumes `Internal/CPack/CPackDeb.cmake` produced coherent `GEN_*` paths; bad script output cascades into missing files or bad metadata.
- Windows permission restoration relies on sidecar `:cmake_mode_t` files; if absent, tar permissions may diverge from intended Unix values.
- Debug-symbol package generation is coupled to `GEN_DBGSYMDIR`, `GEN_BUILD_IDS`, and `GEN_CPACK_DEBIAN_DEBUGINFO_PACKAGE`; partial configuration can silently skip the extra package.

## Test/Build Signals
- Build-time success requires the Debian generator source plus `cmArchiveWrite` and hashing support; runtime on macOS also depends on `dpkg` via the header's `CanGenerate`.
- Packaging emits concrete intermediate files (`control`, `md5sums`, `data.tar.*`, `control.tar.*`) and logs specific archive-add/open failures.
- The code has strong validation signals for bad `Multi-Arch`, bad compression settings, missing staged files, and `CPackDeb.cmake` execution errors.
