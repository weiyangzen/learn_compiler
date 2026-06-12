# Research: sources/gcc/gcc/diagnostics/dumping.cc

## Purpose
Implements common formatting helpers for debug-style `dump(FILE *, int)` routines across the diagnostics subsystem.

## Important APIs/Data Structures
Exports `emit_indent`, `emit_heading`, `emit_string_field`, `emit_bool_field`, `emit_size_t_field`, `emit_int_field`, `emit_unsigned_field`, and `emit_none`.

## Control Flow
Each helper prints a specific indentation or field pattern to a `FILE *`. Higher-level dumps such as `context::dump`, sink dumps, and counter dumps compose these helpers to produce stable, indented debug output without duplicating formatting logic.

## Dependencies
Uses `config.h`, `system.h`, `coretypes.h`, `HOST_SIZE_T_PRINT_DEC`, and the paired header.

## Integration Points
Called from `context.cc` for context, sink, client-data, and counter dumping. Any new diagnostics component that wants dump-style introspection can reuse these helpers.

## Risks
This is intentionally simple, but dump output stability matters for debugging workflows and possibly test harnesses that compare textual dumps. Any formatting change has wide cosmetic impact.

## Test/Build Signals
No selftests here. Confidence comes from the many dump callers that rely on these helpers and from manual/debug usage.
