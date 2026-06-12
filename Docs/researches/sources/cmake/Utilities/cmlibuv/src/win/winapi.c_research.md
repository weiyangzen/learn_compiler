# Research: sources/cmake/Utilities/cmlibuv/src/win/winapi.c

## Purpose
This file centralizes runtime discovery of Windows and NT entry points that libuv's Windows backend wants to use without hard-linking every symbol at build time. It turns a large compatibility surface into a small initialization routine that resolves mandatory and optional procedures and stores them in global function pointers.

## Important APIs/Data Structures
- Global function pointers include `pRtlGetVersion`, `pRtlNtStatusToDosError`, `pNtDeviceIoControlFile`, `pNtQueryInformationFile`, `pNtSetInformationFile`, `pNtQueryVolumeInformationFile`, `pNtQueryDirectoryFile`, `pNtQuerySystemInformation`, and `pNtQueryInformationProcess`.
- Optional subsystem hooks include `pPowerRegisterSuspendResumeNotification`, `pProcessPrng`, `pSetWinEventHook`, `pGetHostNameW`, `pGetFileInformationByName`, and the Windows 7 fallback pointer for `GetSystemTimePreciseAsFileTime`.
- `uv__winapi_init` uses a tagged union to cast `FARPROC` results into strongly typed function pointers without repeating separate temporary variables for each symbol.

## Control Flow
- Initialization starts by obtaining the `ntdll.dll` module handle. Failure is fatal because the Windows backend assumes NT entry points are always present.
- Mandatory NT symbols are resolved via `GetProcAddress`; missing entries call `uv_fatal_error`, terminating startup rather than deferring failure to later call sites.
- Optional libraries are loaded with `LoadLibraryExA(..., LOAD_LIBRARY_SEARCH_SYSTEM32)` or checked with `GetModuleHandleW`. If present, selected symbols are resolved; if absent, the corresponding function pointer is left null.
- On pre-Windows-8 targets, the initializer tries to resolve `GetSystemTimePreciseAsFileTime` from `kernel32.dll` and falls back to `GetSystemTimeAsFileTime` if the precise timer API is unavailable.

## Dependencies
- `uv.h` and `internal.h` for `uv_fatal_error`.
- Type definitions and extern declarations from `winapi.h`.
- Windows loader APIs: `GetModuleHandleW`, `LoadLibraryExA`, and `GetProcAddress`.

## Integration Points
- Every Windows backend file that uses NT entry points or optional modern Win32 APIs depends on this initializer having executed before use.
- `winsock.c` consumes `pNtDeviceIoControlFile`; `util.c` consumes `pNtQueryInformationProcess`, `pNtQuerySystemInformation`, `pRtlGetVersion`, `pGetHostNameW`, `pProcessPrng`, and the precise clock alias; filesystem-related backend files are expected to consume the file and volume query pointers.

## Risks
- Startup is intentionally fail-fast for mandatory symbols. That improves determinism but makes platform drift or loader anomalies fatal during initialization.
- Optional pointers remain nullable, so downstream users must guard them correctly. The code here does not enforce those checks.
- The implementation assumes system DLL resolution through `System32` is the correct security boundary. That is sensible, but any change to deployment or loader policy would affect behavior.

## Test/Build Signals
- This file is mostly about runtime wiring, so compile success only proves the type layer is coherent.
- The strongest runtime signal is whether `uv__once_init` or equivalent backend bootstrap can run on target Windows versions without triggering `uv_fatal_error`.
- Optional symbol paths provide compatibility coverage rather than feature guarantees; tests need old/new Windows variants to verify the fallback branches.
