# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-kunit-tests.c

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-kunit-tests.c`
- Purpose: minimal KUnit coverage for CoreSight topology logic, specifically default sink selection.
- Important symbols: `coresight_test_device()` allocates a fake `coresight_device` and `coresight_platform_data`; `test_default_sink()` builds a synthetic Source -> ETF -> ETR -> CATU graph and asserts `coresight_find_default_sink(src) == etr`.
- Dependencies: KUnit device helpers, CoreSight topology APIs, and internal `coresight_add_out_conn()` from `coresight-platform.c`.
- Integration role: validates graph traversal behavior in isolation from hardware drivers; it shows helpers are not treated as sinks and that a bus source avoids the special processor-source/TRBE path.
- Risks: no NULL-allocation assertions in `coresight_test_device()`; coverage is narrow and only exercises one topology shape.
- Study notes: the comment about avoiding `CORESIGHT_DEV_SUBTYPE_SOURCE_PROC` is significant; default-sink logic has source-subtype-specific behavior elsewhere.
