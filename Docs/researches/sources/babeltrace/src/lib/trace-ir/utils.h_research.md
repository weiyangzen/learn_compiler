# Research: sources/babeltrace/src/lib/trace-ir/utils.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/trace-ir/utils.h`
Provides inline numeric/time utility helpers used by trace/clock code: cycle-to-nanosecond conversion, base-offset computation, ns-from-origin computation, and signed/unsigned bit-width range tests. It depends on `clock-class.h` for `bt_clock_class` fields and is careful about overflow detection, especially around second-to-nanosecond conversion and large cycle values. Risks/notes: conversions use `double` for non-1 GHz frequencies, so precision can be lossy for large values; `bt_util_ns_from_origin_inline()` explicitly documents an unresolved overflow FIXME.
