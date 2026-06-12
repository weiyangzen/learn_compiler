# Research: sources/gcc/gcc/ada/rtfinal.c

## Purpose
`rtfinal.c` implements `__gnat_runtime_finalize`, the low-level runtime shutdown hook called at the end of Ada program execution after higher-level finalization has already been arranged.

## Important APIs/data structures
- Exported `__gnat_runtime_finalize(void)`.
- Shared reference counter `__gnat_rt_init_count`.
- On MinGW, uses `CRITICAL_SECTION ProcListCS` and `HANDLE ProcListEvt`.

## Control flow
The function decrements `__gnat_rt_init_count` and returns early if the runtime is still referenced. On MinGW, when the count reaches zero it additionally destroys the Win32 synchronization objects used by process-wait support. On non-MinGW targets it performs only the reference-count transition.

## Dependencies
- Includes `mingw32.h` on MinGW for Windows types and APIs.
- Depends on `rtinit.c` and related runtime code to maintain `__gnat_rt_init_count` consistently.

## Integration points
- Called from `adafinal`/binder-generated shutdown sequencing.
- Paired directly with `__gnat_runtime_initialize` in `rtinit.c`.

## Risks
- Reference-count imbalance between init and finalize would leak resources or finalize too early.
- On MinGW, synchronization objects must only be torn down after all runtime users are finished.

## Test/build signals
- Build signals are successful compilation on MinGW and non-MinGW branches.
- Runtime signals include repeated initialize/finalize cycles and correct cleanup of Win32 process-list infrastructure on the final release.
