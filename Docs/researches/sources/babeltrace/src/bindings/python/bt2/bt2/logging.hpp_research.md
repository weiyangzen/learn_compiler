# Research: sources/babeltrace/src/bindings/python/bt2/bt2/logging.hpp

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/logging.hpp`
Purpose: header counterpart that exposes the logging level symbol to other native binding translation units. Important symbols/configuration: include guard, `BT_LOG_OUTPUT_LEVEL` macro, and `BT_LOG_LEVEL_EXTERN_SYMBOL(bt_python_bindings_bt2_log_level)`. Dependencies/integration: shared include for native binding files that need the Python binding log level. Risks/study notes: macro order matters because `logging/log.h` expects `BT_LOG_OUTPUT_LEVEL` to be defined before inclusion.
