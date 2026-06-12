# Research: sources/gcc/gcc/m2/pge-boot/GM2Diagnostic.h

## Purpose
This header defines the public bootstrap interface for runtime diagnostics in GNU Modula-2. It supports time-based and memory-based diagnostics, configuration of which diagnostics are enabled, and generation of a formatted diagnostic summary string.

## Important APIs/data structures
- `M2Diagnostic_Diagnostic` is an opaque handle to either a time or memory diagnostic.
- `M2Diagnostic_DiagProc` is a callback wrapper used for iteration over all diagnostics.
- `M2Diagnostic_InitTimeDiagnostic` and `M2Diagnostic_InitMemDiagnostic` construct diagnostics with a formatting template.
- `M2Diagnostic_EnterDiagnostic` / `M2Diagnostic_ExitDiagnostic` measure time for a region.
- `M2Diagnostic_MemIncr`, `MemDecr`, and `MemSet` mutate memory counters.
- `M2Diagnostic_TotalHeapIncr` / `TotalHeapDecr` track process-wide heap usage.
- `M2Diagnostic_Configure`, `SetEnable`, `SetDefaultConfig`, and `Generate` control activation and output.

## Control flow
The intended flow is: create diagnostics during initialization, enter and exit time diagnostics around instrumented regions or update memory counters from allocation sites, optionally reconfigure defaults globally, and call `M2Diagnostic_Generate` to build a report string. The formatting contract supports placeholders like `{1T}`, `{1M}`, `{1P}`, and `{1C}`.

## Dependencies
- `config.h` and `system.h`
- `stdbool.h`
- `GDynamicStrings.h`

## Integration points
- Allocation or instrumentation code can wire memory counters into `MemIncr`/`MemDecr`.
- Runtime or compiler-generated instrumentation can bracket code with `EnterDiagnostic` and `ExitDiagnostic`.
- Consumers of the output use the returned `DynamicStrings_String` from `Generate`.

## Risks
- The formatting mini-language is only documented in comments, so callers must match the exact placeholder set.
- The interface is global-state driven rather than context-based, which suggests shared mutable state across the process.
- Opaque handles hide representation details but also make misuse detection depend entirely on runtime checks.

## Test/build signals
- This generated header is paired with `GM2Diagnostic.cc`, so behavior should be validated in that implementation.
- Inclusion of `config.h` and `system.h` suggests it is expected to compile in the GCC bootstrap environment, not as a standalone utility library.
- The rich comment contract around format placeholders is a strong signal that tests should focus on formatting semantics as well as raw counter updates.
