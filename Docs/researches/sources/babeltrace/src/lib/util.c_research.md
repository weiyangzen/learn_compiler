# Research: sources/babeltrace/src/lib/util.c

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/util.c`
Exports the public `bt_util_clock_cycles_to_ns_from_origin()` wrapper around the inline trace-IR utility functions. It validates frequency and `offset_cycles < frequency`, computes the base offset with overflow detection, then converts cycles to ns-from-origin and maps failures to `BT_FUNC_STATUS_OVERFLOW_ERROR`. Integration note: this is the API-facing bridge from `babeltrace2/babeltrace.h` into the internal inline helpers.
