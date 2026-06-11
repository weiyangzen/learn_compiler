# Research: sources/binutils-gdb/gold/debug.h

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/debug.h`
- Purpose: centralizes gold’s internal debug-category flags and the `gold_debug` macro.
- Important symbols:
  - Bitflags: `DEBUG_TASK`, `DEBUG_SCRIPT`, `DEBUG_FILES`, `DEBUG_RELAXATION`, `DEBUG_INCREMENTAL`, `DEBUG_LOCATION`, `DEBUG_TARGET`, `DEBUG_PLUGIN`, `DEBUG_ALL`.
  - `debug_string_to_enum(const char*)`: converts a user/debug string into combined flags using substring matching.
  - `gold_debug(TYPE, ...)`: emits through `parameters->errors()->debug(...)` only if `is_debugging_enabled(TYPE)`.
- Dependencies: `parameters.h`, `errors.h`, `<cstring>`, and an externally provided `is_debugging_enabled`.
- Integration role: shared debugging surface used by subsystems like descriptor management, file lookup, and DWARF line mapping.
- Risks:
  - `debug_string_to_enum` uses `strstr`, so matching is substring-based, not token-based; unexpected composites are possible.
  - The macro depends on global `parameters`; it is not standalone.
- Study notes: when tracing file lookup or addr2line behavior, `DEBUG_FILES` and `DEBUG_LOCATION` are the categories to watch.
