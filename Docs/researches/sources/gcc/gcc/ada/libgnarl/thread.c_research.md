# Research: sources/gcc/gcc/ada/libgnarl/thread.c

## Purpose

`libgnarl/thread.c` supplies small thread/runtime portability helpers for GNARL, GNAT’s tasking runtime. It mainly bridges clock-selection differences for pthread condition variables and provides a fallback implementation for querying clock resolution on Apple platforms that lack the standard POSIX path expected elsewhere.

## Important APIs/data structures

- Exported helpers:
  - `__gnat_pthread_condattr_setup`
  - `__gnat_clock_get_res`
- Key external types/macros:
  - `pthread_condattr_t`
  - `CLOCK_RT_Ada`, `CLOCK_REALTIME` from `s-oscons.h`
  - Apple Mach clock types such as `clock_serv_t`, `clock_attr_t`

## Control flow

- `__gnat_pthread_condattr_setup` is selected at compile time:
  - when `CLOCK_RT_Ada != CLOCK_REALTIME`, it calls `pthread_condattr_setclock(attr, CLOCK_RT_Ada)` so condition variables use the Ada-selected clock
  - otherwise a dummy version accepts an opaque pointer and returns `0`, avoiding any hard dependency on `pthread.h`
- `__gnat_clock_get_res` is mostly a fallback:
  - on Apple, it asks Mach for `SYSTEM_CLOCK`, queries `CLOCK_GET_TIME_RES`, and returns the nanosecond resolution on success
  - on any failure, and on non-Apple targets, it returns `0`

## Dependencies

- Local runtime constant header:
  - `s-oscons.h`
- Conditional POSIX dependencies:
  - `pthread.h`, `time.h` when non-default clock support is needed
- Apple-specific Mach interfaces:
  - `mach/mach.h`
  - `mach/clock.h`

## Integration points

- Used by GNARL tasking code that initializes condition-variable attributes and needs them aligned with the runtime’s chosen real-time clock.
- `__gnat_clock_get_res` provides an OS-specific substitute where POSIX `clock_getres` support is absent or unsuitable, letting Ada runtime time services still inspect clock resolution.
- The dummy `__gnat_pthread_condattr_setup` keeps higher-level code uniform even on platforms where no attribute setup is needed.

## Risks

- Clock consistency is the main semantic risk: if `CLOCK_RT_Ada` differs from `CLOCK_REALTIME` and the setup call is missed, timed waits could use the wrong clock domain.
- The Apple clock-resolution path depends on Mach APIs and returns `0` on failure, so callers must treat `0` as “unknown/error”, not a valid resolution.
- The dual signatures for `__gnat_pthread_condattr_setup` (`pthread_condattr_t *` versus `void *`) rely on compile-time consistency across callers and declarations.

## Test/build signals

- Build signals:
  - successful compilation depends on whether the selected branch pulls in `pthread.h` or Mach headers
  - Apple builds exercise the Mach clock path; other targets compile the generic return-0 branch
- Behavioral signals:
  - when `CLOCK_RT_Ada != CLOCK_REALTIME`, condition attributes should carry the Ada clock via `pthread_condattr_setclock`
  - on Apple, `__gnat_clock_get_res` should return a positive nanosecond value when the Mach query succeeds
  - on unsupported/failure paths, `__gnat_clock_get_res` should cleanly return `0`
- There are no local tests. Validation is indirect through tasking timed-wait behavior and runtime time-service correctness on the affected platforms.
