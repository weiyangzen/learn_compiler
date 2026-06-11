# Research: sources/babeltrace/include/babeltrace2/logging-defs.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/logging-defs.h`
- Purpose: internal macro definitions for logging levels used by preprocessor conditionals.
- Important symbols: `__BT_LOGGING_LEVEL_TRACE`, `_DEBUG`, `_INFO`, `_WARNING`, `_ERROR`, `_FATAL`, `_NONE`.
- Dependencies: none beyond umbrella include discipline; intentionally has no include guard so repeated inclusion is safe.
- Integration role: feeds `logging.h` enum values and likely compile-time logging macro selection elsewhere in the project.
- Risks: the file explicitly says it is not API even though it is installed in headers. External code should rely on `bt_logging_level`, not these macro names. `__BT_LOGGING_LEVEL_NONE` being `0xff` means consumers should not assume dense/sequential levels.
- Study notes: repeated-include safety is deliberate and matters for macro-driven build configuration.
