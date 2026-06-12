# Research: sources/gcc/gcc/m2/pge-boot/GM2Diagnostic.cc

## Purpose
This file implements GNU Modula-2's bootstrap diagnostics subsystem. It maintains a global linked list of time and memory diagnostics, tracks total heap and process runtime, and renders enabled diagnostics through a small formatting language.

## Important APIs/data structures
- `M2Diagnostic__T1` is the concrete diagnostic node, holding name, format, enable flag, next pointer, and a tagged union for either time or memory data.
- `M2Diagnostic_timeDiag` stores `count`, `total`, `enter`, and `exit_` `Selective_Timeval` values.
- `M2Diagnostic_memDiag` stores up to `MaxParam` long-cardinal counters.
- Global state includes `Head`, `TotalHeap`, `StartTime`, `TotalTime`, and the output accumulator `Output`.
- Helper routines such as `Decimal`, `Hexadecimal`, `DescribeMemory`, `DescribeTime`, and `DescribePercent` implement placeholder rendering.

## Control flow
- `_M2_M2Diagnostic_init` initializes global counters, starts the process timer baseline, and sets default enable flags.
- `InitTimeDiagnostic` and `InitMemDiagnostic` allocate a new diagnostic node, initialize type-specific state, and push it onto the head of the global list.
- `EnterDiagnostic` snapshots the enter time and increments a call count; `ExitDiagnostic` snapshots exit time and accumulates elapsed time into the diagnostic total.
- Memory diagnostics are updated through `MemIncr`, `MemDecr`, and `MemSet`; process-wide heap counters are tracked separately by `TotalHeapIncr` and `TotalHeapDecr`.
- `Configure` sets global defaults and reapplies them to existing diagnostics via `ForeachDiagDo`.
- `Generate` clears the global output buffer, iterates all diagnostics, and calls `FormatDiag`, which scans the format string and expands placeholders through `ParamSpec`.

## Dependencies
- `GSelective.h` for time values and `gettimeofday` access
- `GStringConvert.h` for numeric-to-string conversion
- `GStorage.h` and `GDynamicStrings.h` for allocation and string assembly
- `GM2RTS.h` for fatal error paths
- `GASCII.h` and `Gmcrts.h`

## Integration points
- Allocation instrumentation can keep `TotalHeap` and per-diagnostic memory counters in sync.
- Compiler or runtime instrumentation can surround measured regions with `EnterDiagnostic` and `ExitDiagnostic`.
- The generated report string is intended for higher-level reporting or logging code rather than direct file output here.

## Risks
- All diagnostics live in shared global state, so concurrent measurement from multiple threads would race.
- Placeholder parsing is strict and calls `M2RTS_HALT` on unexpected format characters or invalid parameter numbers.
- `Generate` iterates diagnostics in linked-list order, which is reverse creation order because new nodes are pushed to the head.
- Percent computations truncate to integer percentages and divide by totals that may still be zero early in execution.
- The system is compiled with `EnableDiagnostics` as a constant `true`, but the logic still assumes diagnostics may be globally disabled, which adds dead-looking branches that can hide expectations.

## Test/build signals
- The code contains a self-describing format language, so regression tests should cover placeholder expansion, time formatting, memory-unit formatting, and default-enable behavior.
- Bootstrap-oriented helper usage (`DynamicStrings`, `Selective`, `StringConvert`) shows that this is meant to run inside the generated runtime, not as a libc-only profiling utility.
- The Modula-2-to-C generation style is visible in the tagged-union switches and `_init` hook, which is useful when mapping failures back to the original `M2Diagnostic.mod`.
