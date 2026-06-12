# Research: sources/cmake/Source/cmInstallAndroidMKExportGenerator.cxx

## Purpose
Implements the Android.mk-specific install export generator by wiring the generic export-install base class to the Android.mk export-file backend.

## Important APIs/Data Structures
- `cmInstallAndroidMKExportGenerator` constructor forwards common export-install parameters to `cmInstallExportGenerator`.
- It initializes `EFGen` with `cmExportInstallAndroidMKGenerator`.

## Control Flow
Construction delegates shared destination/component/configuration handling to the base class, then replaces the abstract export-file generator with the Android.mk implementation. The destructor is defaulted.

## Dependencies
Depends on `cmInstallExportGenerator`, `cmExportInstallAndroidMKGenerator`, `cmExportInstallFileGenerator`, `cmDiagnosticContext`, and `cmExportSet`.

## Integration Points
This file is the adapter between `install(EXPORT_ANDROID_MK ...)` parsing in `cmInstallCommand.cxx` and the export-file generation backend that emits Android.mk content.

## Risks
All behavior relies on the base class and backend generator; this wrapper can only fail indirectly through mismatched constructor parameters or backend expectations.

## Test/Build Signals
Build signal is mainly constructor compatibility with the base and backend classes. Runtime confidence comes from Android.mk export install tests, not from this file in isolation.
