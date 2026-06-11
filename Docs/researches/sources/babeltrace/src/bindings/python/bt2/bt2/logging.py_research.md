# Research: sources/babeltrace/src/bindings/python/bt2/bt2/logging.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/logging.py`
Purpose: Python-facing logging enum and global/minimal logging level helpers. Important symbols: `LoggingLevel`, `get_minimal_logging_level()`, `get_global_logging_level()`, `set_global_logging_level()`. Dependencies/integration: thin wrapper over `native_bt.logging_*` with type checking via `bt2_utils`. Risks/study notes: `set_global_logging_level()` returns the raw native result instead of normalizing/raising through `_handle_func_status()`, unlike much of the rest of the binding.
