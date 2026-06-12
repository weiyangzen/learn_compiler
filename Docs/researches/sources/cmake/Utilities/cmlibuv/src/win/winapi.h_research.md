# Research: sources/cmake/Utilities/cmlibuv/src/win/winapi.h

## Purpose
This header is the Windows compatibility contract for libuv's backend. It supplements incomplete SDKs and MinGW environments with missing NTSTATUS constants, control-code macros, file-system and process structures, enum values, callback typedefs, and extern declarations for function pointers resolved at runtime.

## Important APIs/Data Structures
- NTSTATUS support macros such as `NT_SUCCESS`, `NT_INFORMATION`, `NT_WARNING`, `NT_ERROR`, and the corrected `NTSTATUS_FROM_WIN32`.
- Filesystem and reparse-related structures including `REPARSE_DATA_BUFFER`, `IO_STATUS_BLOCK`, `FILE_*_INFORMATION` variants, `FS_INFORMATION_CLASS`, and `FILE_STAT_BASIC_INFORMATION`.
- Process and CPU inspection types including `PROCESS_BASIC_INFORMATION` and `SYSTEM_PROCESSOR_PERFORMANCE_INFORMATION`.
- Function-pointer typedefs for `sRtlGetVersion`, `sRtlNtStatusToDosError`, `sNtDeviceIoControlFile`, `sNtQueryInformationFile`, `sNtSetInformationFile`, `sNtQueryVolumeInformationFile`, `sNtQueryDirectoryFile`, `sNtQuerySystemInformation`, `sNtQueryInformationProcess`, `sPowerRegisterSuspendResumeNotification`, `sProcessPrng`, `sSetWinEventHook`, `uv_sGetHostNameW`, `sGetFileInformationByName`, and optionally `sGetSystemTimePreciseAsFileTime`.
- Extern declarations at the end of the file expose the resolved function pointers as shared backend globals.

## Control Flow
- There is no runtime control flow here; the logic is compile-time and preprocessor-driven.
- The header first defines missing status codes and helper macros, then fills in missing structure and enum declarations, then introduces function-pointer typedefs and extern variables.
- Conditional sections gate declarations on SDK version macros such as `NTDDI_VERSION` and target macros such as `_WIN32_WINNT`, allowing the same backend code to compile against older Windows headers.

## Dependencies
- Native `windows.h` plus whatever subset of Win32 declarations the active SDK already provides.
- Consumers include most of the vendored `cmlibuv/src/win` backend, especially code that calls NT APIs directly or interprets NTSTATUS values.

## Integration Points
- `winapi.c` provides the definitions for the extern pointers declared here.
- `winsock.h` relies on control-code and status infrastructure from this header for AFD interactions.
- Files such as `util.c` and filesystem modules use the process, file, and version-query declarations to avoid depending on newer SDKs.

## Risks
- This file is ABI-sensitive. Any mismatch with real Windows structure layouts or enum values would produce subtle runtime corruption rather than simple compile failures.
- It intentionally duplicates pieces of Windows headers; as upstream SDKs evolve, name collisions or semantic drift are possible.
- The header spans a very wide surface area, so a change made for one compatibility issue can affect unrelated backend modules.

## Test/Build Signals
- The primary signal is cross-toolchain compilation on older MSVC/MinGW/SDK combinations where system headers are incomplete.
- Because many definitions mirror undocumented or semi-documented NT structures, runtime validation across supported Windows releases is as important as compile coverage.
- The corrected `NTSTATUS_FROM_WIN32` macro is an explicit signal that this header exists to normalize behavior that vendor headers historically got wrong.
