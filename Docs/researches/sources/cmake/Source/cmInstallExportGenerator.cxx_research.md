# Research: sources/cmake/Source/cmInstallExportGenerator.cxx

## Purpose
Implements the common install-time script generation for export files, including temp-file generation, main install rules, config-specific companion files, and cleanup of stale per-config exports.

## Important APIs/Data Structures
- Constructor records `ExportSet`, file permissions, export file name, namespace, and optional C++ modules directory, and registers itself with the export set.
- `Compute` binds the local generator and asks the export set to compute target-export metadata.
- `TempDirCalculate`, `ComputeTempDir`, and `GetTempDir` manage a hashed temp directory under `CMakeFiles/Export`.
- `GenerateScript`, `GenerateScriptConfigs`, and `GenerateScriptActions` cooperate with the backend `EFGen` (`cmExportInstallFileGenerator`).

## Control Flow
Script generation first rejects empty export sets, creates a temp directory, selects the main import file path, configures the backend with the export file path, namespace, and configuration list, and asks it to generate import files. The base install-generator logic then emits the main install rule. Config-specific logic adds extra install rules for per-config import files and C++ module metadata, while also writing cleanup code that removes obsolete config files when the main export file changes.

## Dependencies
Depends on `cmExportSet`, `cmExportInstallFileGenerator`, `cmLocalGenerator`, `cmScriptGenerator`, `cmInstallType`, `cmCryptoHash`, and `cmSystemTools`.

## Integration Points
This is the shared base for CMake config exports, Android.mk exports, and package-info exports. It mediates between parsed install commands, export-set metadata, and backend-specific file generation.

## Risks
Correctness depends on backend-produced file lists and globs staying aligned with cleanup logic. The cleanup code manipulates installed files directly, so wrong globs could remove unrelated config-specific artifacts.

## Test/Build Signals
High-signal tests include export-set emptiness diagnostics, multi-config exports, C++ module side files, and replacement of previously installed per-config export files.
