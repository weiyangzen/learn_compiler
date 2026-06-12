# Research: sources/cmake/Source/cmFileInstaller.cxx

## Purpose
This file implements `cmFileInstaller`, the `file(INSTALL)` specialization built on `cmFileCopier`. It adds install manifests, install-type semantics, symlink/copy mode selection, destination rewriting via `DESTDIR`, user-facing messages, and stricter validation around install-specific options.

## Important APIs/Data Structures
- The constructor disables source-permission inheritance by default, reads `CMAKE_INSTALL_ALWAYS`, and loads `CMAKE_INSTALL_MANIFEST_FILES`.
- `ManifestAppend` maintains the semicolon-delimited install manifest, trimming any `DESTDIR` prefix using `DestDirLength`.
- `InstallFile` is the core override for symlink-oriented install modes such as `ABS_SYMLINK`, `REL_SYMLINK`, and `*_OR_COPY`.
- `Parse`, `CheckKeyword`, `CheckValue`, `GetTargetTypeFromString`, and `HandleInstallDestination` implement install-specific argument validation.
- State fields inherited from the header-side class are exercised heavily: `InstallType`, `InstallMode`, `Optional`, `Rename`, `Message*`, and `Destination`.

## Control Flow
Construction captures environment and manifest state. `Parse` delegates to `cmFileCopier::Parse`, then enforces rename restrictions, normalizes destination handling, checks message-option exclusivity, and resolves `CMAKE_INSTALL_MODE`. At execution time, `Install` special-cases empty-source directory creation, `ReportCopy` emits status plus manifest updates, and `InstallFile` either defers to plain copying or creates symlinks after relative-path validation, destination cleanup, directory creation, and optional fallback-to-copy behavior.

## Dependencies
The implementation depends on `cmSystemTools` for path rewriting, env access, symlink operations, file removal, and directory creation. It uses `cmMakefile` for status output and manifest persistence, `cmExecutionStatus` for errors, `cmFSPermissions` for executable-bit defaults, and `cmInstallMode`/`cmInstallType` enums to decode user intent.

## Integration Points
This file is the concrete bridge from generated install scripts into the generic `cmFileCopier` pipeline. It integrates with the CMake cache/makefile environment through `CMAKE_INSTALL_MANIFEST_FILES`, `CMAKE_INSTALL_ALWAYS`, `CMAKE_INSTALL_MODE`, and `DESTDIR`, and it relies on `cmFileCopier` for ordinary file and directory copying.

## Risks
Environment-dependent behavior is the biggest risk. `DESTDIR` rejects relative and network-style destinations, symlink mode selection can silently fall back to copying in `*_OR_COPY` modes, and relative-symlink mode can fail when a reversible relative path cannot be computed. Manifest trimming depends on `DestDirLength`, so incorrect prefix handling would corrupt recorded install paths. Message flags are mutually exclusive and must stay validated before execution.

## Test/Build Signals
The file exposes several natural verification points: manifest updates, rename validation, `TYPE` decoding, `DESTDIR` rewriting, symlink creation versus copy fallback, and executable-bit defaults for program/library installs. Build behavior is platform-sensitive because symlink creation and path semantics differ across hosts.
