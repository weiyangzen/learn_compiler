# Research: sources/gcc/gcc/m2/mc-boot/GM2Diagnostic.cc

## Purpose
`GM2Diagnostic.cc` implements optional runtime diagnostics for time and memory usage. It lets code register named diagnostics, accumulate timing or allocation counters, configure enablement defaults, and generate formatted human-readable reports.

## Important APIs/data structures
- Public creation/configuration APIs are `M2Diagnostic_InitTimeDiagnostic`, `M2Diagnostic_InitMemDiagnostic`, `M2Diagnostic_SetEnable`, `M2Diagnostic_SetDefaultConfig`, `M2Diagnostic_Configure`, `M2Diagnostic_Lookup`, `M2Diagnostic_GetName`, `M2Diagnostic_ForeachDiagDo`, and `M2Diagnostic_Generate`.
- Public mutation APIs are `M2Diagnostic_EnterDiagnostic`, `M2Diagnostic_ExitDiagnostic`, `M2Diagnostic_MemIncr`, `M2Diagnostic_MemDecr`, `M2Diagnostic_MemSet`, `M2Diagnostic_TotalHeapIncr`, and `M2Diagnostic_TotalHeapDecr`.
- `M2Diagnostic__T1` is the main diagnostic node. It stores name, format string, enable flag, next pointer, type tag, and either `timeDiag` or `memDiag` state.
- Time diagnostics track `count`, `total`, `enter`, and `exit_` `Selective_Timeval` objects. Memory diagnostics track up to `MaxParam` unsigned parameters.
- Global state includes linked-list head `Head`, output buffer `Output`, heap total `TotalHeap`, default enable flags, and start/total time values.

## Control flow
- `_M2_M2Diagnostic_init` initializes global counters, creates the start-time context with `CreateStartTime`, resets the linked list, and applies default enablement values.
- `M2Diagnostic_InitTimeDiagnostic` and `M2Diagnostic_InitMemDiagnostic` allocate a diagnostic node, duplicate the supplied name/format into `DynamicStrings`, initialize type-specific storage, prepend the node to `Head`, and return it.
- Time measurement is split between `M2Diagnostic_EnterDiagnostic` and `M2Diagnostic_ExitDiagnostic`. Entry increments the count and snapshots the entry time; exit snapshots the exit time and accumulates the delta into the diagnostic total.
- Memory mutation APIs validate the parameter number with `CheckParam` and then update the selected counter in the diagnostic record.
- `M2Diagnostic_Generate` rebuilds the global `Output` string from scratch and walks every diagnostic with `FormatDiag`, which parses the format string and replaces parameter markers by dispatching through `ParamSpec`, `DescribeMemory`, `DescribeTime`, `DescribePercent`, `Decimal`, `Hexadecimal`, and `Count`.
- `M2Diagnostic_Configure` updates global default flags and reapplies them across all registered diagnostics through `M2Diagnostic_ForeachDiagDo`.

## Dependencies
- `GSelective` supplies wall-clock time structures and `gettimeofday`-style access used for timing diagnostics.
- `GDynamicStrings` stores names, formats, intermediate output, and rendered report text.
- `GStringConvert` formats memory/time counters into decimal and hexadecimal string forms.
- `GStorage` allocates diagnostic nodes.
- `GM2RTS` is used for fatal assertions and impossible-state halts.
- `GASCII` provides newline handling and other character constants for formatting.

## Integration points
- Instrumented runtime or library code can allocate a named diagnostic once, then call enter/exit or memory counter updates around hot paths or allocators.
- The total-heap APIs are clearly meant to be called by storage-management code so formatted reports can express per-diagnostic usage as a percentage of process-wide allocation.
- `M2Diagnostic_Generate` produces a single string report suitable for logging, dumping to stderr, or embedding in higher-level diagnostics.

## Risks
- Diagnostics are gated by the compile-time `EnableDiagnostics` constant, so code may call into this subsystem and receive `NULL` handles when diagnostics are disabled.
- The module uses global mutable state with no locking; concurrent updates would race.
- `Output` is global and reused across generations, so consumers should treat the returned string as shared module-owned state unless they duplicate it.
- Time accounting depends on paired enter/exit calls and uses assertions rather than graceful recovery for misuse.
- Format parsing is custom and string-driven; malformed format specs can trigger errors or incomplete output rather than robust degradation.

## Test/build signals
- The combination of explicit init hooks, linked-list registration, and formatter logic suggests tests should cover both instrumentation updates and final string rendering.
- Default enable flags start false, which is a signal that diagnostic output is opt-in and should be tested both enabled and disabled.
- Because the implementation is generated and formatting-heavy, regression tests around format tokens like `{1T}`, `{1C}`, `{1P}`, `{1M}`, `{1d}`, and `{1x}` would provide high signal.
