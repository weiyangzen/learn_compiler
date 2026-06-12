# Research: sources/gcc/libgcc/config/gcn/unwind-gcn.c

## Purpose
Provides a stub unwinding implementation for GCN so libgcc exports the expected symbols even though real EH/backtrace support is not implemented.

## Important APIs/Data Structures
- Raise/resume entry points abort immediately.
- `_Unwind_DeleteException` only runs the registered cleanup callback when present.
- Backtrace/IP helpers return trivial placeholder values.

## Control Flow
Most code paths terminate through `__builtin_abort`; the only substantive path checks for a cleanup function during exception deletion and invokes it.

## Dependencies
Depends on `unwind.h` declarations and GCC builtins.

## Integration Points
This file satisfies link-time unwind symbol requirements for amdgcn builds.

## Risks
Programs can link successfully and still abort on first real unwind attempt, so symbol presence alone overstates capability.

## Test/Build Signals
Build signal is symbol presence in libgcc; runtime signal is mainly negative, with EH tests expected to abort or be skipped.
