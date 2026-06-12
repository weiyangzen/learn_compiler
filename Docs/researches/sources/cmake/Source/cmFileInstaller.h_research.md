# Research: sources/cmake/Source/cmFileInstaller.h

## Purpose
`cmFileInstaller` declares the install-oriented subclass of `cmFileCopier`. It adds install-type and install-mode policy, optional-source handling, destination manifest tracking, rename support, and install-specific parsing/reporting overrides.

## Important APIs/Data Structures
- Overrides include `ToName`, `ReportCopy`, `ReportMissing`, `Install`, `InstallFile`, `Parse`, `CheckKeyword`, `CheckValue`, and `DefaultFilePermissions`.
- Additional helpers `ManifestAppend`, `GetTargetTypeFromString`, and `HandleInstallDestination` define the install-specific extension points.
- Key state includes `InstallType`, `InstallMode`, `Optional`, `MessageAlways`, `MessageLazy`, `MessageNever`, `DestDirLength`, `Rename`, and `Manifest`.
- The parser extends the base `Doing*` state machine with `DoingType` and `DoingRename`.

## Control Flow
The design indicates that install invocations still enter through the inherited copy pipeline, but this subclass intercepts parsing and file execution to apply install semantics before or instead of plain copying. Reporting hooks also convert lower-level copy events into install-manifest and user-message updates.

## Dependencies
The header depends directly on `cmFileCopier`, `cmInstallMode`, and `cmInstallType`. It also relies on `cmExecutionStatus` through the inherited constructor contract.

## Integration Points
This type is the boundary between generated `file(INSTALL)` commands and the generic copy framework. It integrates with CMake manifest bookkeeping and with install-mode environment settings implemented in the corresponding `.cxx`.

## Risks
The subclass introduces several interacting flags whose combinations matter: message options are exclusive, rename is only valid for certain install types, and install mode may replace copying with symlink creation. Any future extension has to preserve the base parser invariants while keeping manifest and destination bookkeeping consistent.

## Test/Build Signals
Tests should exercise the override matrix rather than only the base copier path: optional missing files, rename rules, executable permission defaults, symlink modes, and manifest persistence. Build impact is low in the header itself, but it defines the ABI surface for the install implementation.
