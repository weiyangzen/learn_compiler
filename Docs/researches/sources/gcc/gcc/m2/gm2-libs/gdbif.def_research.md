# Research: sources/gcc/gcc/m2/gm2-libs/gdbif.def

## Purpose
Declares a tiny debugging coordination interface used to attach GDB to Modula-2 shared-library scenarios.

## Important APIs/Data Structures
Exports `sleepSpin`, `finishSpin`, and `connectSpin`. The interface centers on an implied shared boolean state named in the comments as `mustWait`; no explicit data structure is exposed.

## Control Flow
Expected flow is: one side enters `sleepSpin`, another releases it through `finishSpin`, and then `connectSpin` serves as a deliberate breakpoint anchor. The file itself only declares that protocol.

## Dependencies
Depends on an implementation module that maintains the spin state and likely uses timing primitives such as sleep.

## Integration Points
Supports debugging workflows rather than compiler semantics. It is intended for runtime/library code that must pause execution until a debugger is attached, especially in shared-library contexts where early breakpoints are hard to hit.

## Risks
Spin-based debug synchronization is intrusive and can deadlock or hang if `finishSpin` is never called. The interface is operationally useful but not suitable for production synchronization.

## Test/Build Signals
Build success requires the three exported symbols to exist. Practical validation is manual: set a breakpoint on `connectSpin`, trigger `sleepSpin`, release it via `finishSpin`, and confirm the debugger catches the handoff.
