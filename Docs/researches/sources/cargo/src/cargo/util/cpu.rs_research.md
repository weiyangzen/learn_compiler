# Research: sources/cargo/src/cargo/util/cpu.rs

## Purpose
This file provides a small cross-platform abstraction for sampling aggregate CPU state and computing percent idle time between two snapshots.

## Important APIs/data structures
- Public `State(imp::State)` wrapper.
- Public methods:
  - `State::current`
  - `State::idle_since`.
- Platform-specific `imp` modules for Linux, macOS, Windows, and a fallback unsupported implementation.

## Control flow
Callers capture two `State` snapshots and then call `idle_since` on the newer one. Each platform backend gathers cumulative CPU tick counters from OS-specific APIs (`/proc/stat`, Mach `host_processor_info`, `GetSystemTimes`). Idle percentage is then computed from deltas between successive snapshots rather than from absolute counters.

## Dependencies
Standard `io` plus platform-specific FFI or file reads:
- Linux reads `/proc/stat`.
- macOS uses Mach APIs.
- Windows uses `windows_sys::Win32::System::Threading::GetSystemTimes`.

## Integration points
This is a low-level utility for progress or job-scheduling logic that wants system load information in a uniform form.

## Risks
- The unsupported-platform backend returns an error for sampling and leaves `pct_idle` unimplemented.
- Linux/macOS arithmetic mostly uses direct subtraction, so counter regression would panic or wrap if OS data were malformed.
- macOS code depends on raw unsafe FFI and manual deallocation.

## Test/build signals
There are no unit tests. Build confidence comes from narrow API surface and explicit `cfg` partitioning per platform.
