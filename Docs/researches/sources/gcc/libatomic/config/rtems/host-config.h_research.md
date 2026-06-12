# Research: sources/gcc/libatomic/config/rtems/host-config.h

## Purpose
Connects libatomic’s generic protection fallback to RTEMS-provided interrupt-level protection primitives instead of mutex hashing.

## Important APIs/Data Structures
- `<machine/_libatomic.h>` supplies `_Libatomic_Protect_start` and `_Libatomic_Protect_end`.
- `protect_start(void *ptr)` returns the previous interrupt/protection state as a `UWORD`.
- `protect_end(void *ptr, UWORD isr_level)` restores that state.

## Control Flow
The header installs inline wrappers around the RTEMS machine hooks and then includes the next `host-config.h`. Runtime behavior is a straight call to start protection on entry and restore the captured state on exit.

## Dependencies
- RTEMS machine header `<machine/_libatomic.h>`.
- Generic libatomic fallback code that expects `protect_start`/`protect_end` semantics.

## Integration Points
Any libatomic slow path using `protect_start` and `protect_end` will use RTEMS interrupt masking or equivalent board-level protection rather than pthread-style locking. The companion `config/rtems/lock.c` separately exposes `_Libatomic_Lock_n` wrappers for code paths that require explicit range locking APIs.

## Risks
This layer assumes the RTEMS machine hooks provide atomicity strong enough for libatomic fallbacks and that the returned `UWORD` is sufficient to restore state correctly. Because it bypasses a mutex model entirely, behavior may differ substantially from POSIX targets under preemption or interrupt-heavy workloads.

## Test/Build Signals
RTEMS-targeted builds should fail quickly if `<machine/_libatomic.h>` is missing, making that header a clear integration dependency. Runtime validation should emphasize interrupt/preemption safety of fallback atomics rather than just thread-level mutual exclusion.
