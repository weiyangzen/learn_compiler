# Research: sources/gcc/gcc/m2/gm2-libs-log/TimeDate.def

## Purpose
`TimeDate` exists to legacy compatibility - you are advised to use cleaner designed modules based on 'man 3 strtime' and friends for new projects as the day value here is ugly. [it was mapped onto MSDOS pre 2000].

## Important APIs/data structures
- qualified export surface includes Time, GetTime, SetTime, CompareTime, TimeToZero, TimeToString.
- Type layer: `Time, END`.
- Procedure/API entry points: `GetTime`, `SetTime`, `CompareTime`, `TimeToZero`, `TimeToString`.
- Source comments highlight: `GetTime` SetTime - does nothing, but provides compatibility with the Logitech-3.0 library.; `SetTime` CompareTime - compare two dates and time which returns: -1 if t1 < t2 0 if t1 = t2 1 if t1 > t2; `CompareTime` TimeToZero - initializes, t, to zero.; `TimeToZero` TimeToString - convert time, t, to a string. The string, s, should be at least 19 characters long and the returned string will be yyyy-mm-dd hh:mm:ss.

## Control flow
- The interface is organized in source order around `GetTime, SetTime, CompareTime, TimeToZero, TimeToString`.
- Because this is a `.def` interface, the main flow signal comes from grouped declarations and the comments above them, not from executable statements.
- Commented routines such as `GetTime, SetTime, CompareTime, TimeToZero` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `TimeDate` integrates with the runtime/scheduler layer, so downstream code depends on it for process state, timing, termination, or signal-facing hooks.
- External code binds to the interface through `GetTime, SetTime, CompareTime, TimeToZero, TimeToString` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- The interface exposes low-level or stateful operations, so misuse can corrupt process state, scheduling, memory, or termination behavior rather than fail locally.
- Opaque or underspecified types such as `Time, END` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `TimeDate` and touches representative entry points such as `GetTime, SetTime, CompareTime, TimeToZero, TimeToString`.
