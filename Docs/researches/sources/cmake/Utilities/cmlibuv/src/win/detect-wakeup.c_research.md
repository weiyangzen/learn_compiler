# Research: sources/cmake/Utilities/cmlibuv/src/win/detect-wakeup.c

## Purpose
Registers a Windows suspend/resume notification callback so libuv can wake all active loops after the system resumes from sleep.

## Important APIs/data structures
- `uv__init_detect_system_wakeup(void)`: one-shot subsystem initialization entry.
- `uv__register_system_resume_callback(void)`: registers the callback if the WinAPI function pointer is available.
- `uv__system_resume_callback(PVOID Context, ULONG Type, PVOID Setting)`: receives power notifications and calls `uv__wake_all_loops()` on resume events.
- Depends on `pPowerRegisterSuspendResumeNotification` from `winapi.h`.

## Control flow
Initialization is intentionally minimal: `uv__init_detect_system_wakeup` just delegates to the registration helper. That helper exits early on platforms where `PowerRegisterSuspendResumeNotification` is unavailable, otherwise it fills `_DEVICE_NOTIFY_SUBSCRIBE_PARAMETERS` with `uv__system_resume_callback` and requests callback-style notifications. The callback checks the event type and wakes every registered libuv loop only for `PBT_APMRESUMESUSPEND` and `PBT_APMRESUMEAUTOMATIC`.

## Dependencies
- Includes `uv.h`, `internal.h`, and `winapi.h`.
- Uses Windows power-management notification APIs and constants.
- Calls `uv__wake_all_loops()` implemented in `win/core.c`.

## Integration points
- Invoked during Windows library initialization from `uv__init` in `win/core.c`.
- Relies on the global loop registry maintained by `win/core.c` to broadcast wakeups.

## Risks
- Registration failures are ignored; systems without the callback support silently fall back to no explicit wake-on-resume behavior.
- The registration handle is not persisted or explicitly deregistered here, so lifetime is delegated entirely to OS process teardown semantics.

## Test/build signals
- Behavior is version-sensitive: the comment notes this path only works on Windows 8 and above.
- Effective validation requires suspend/resume integration testing or a mocked callback path; unit coverage alone would not prove wake behavior.
