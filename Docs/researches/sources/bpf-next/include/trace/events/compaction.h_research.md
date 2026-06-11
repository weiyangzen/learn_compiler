# Research: sources/bpf-next/include/trace/events/compaction.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/compaction.h`
- Purpose: tracepoints for memory compaction scanning, migration, begin/end, suitability/defer decisions, and `kcompactd` wake/sleep behavior.
- Important symbols/configuration: `mm_compaction_isolate_template`, `mm_compaction_suitable_template`, `mm_compaction_defer_template`, and `kcompactd_wake_template` factor shared field layouts; `COMPACTION_STATUS`, `ZONE_TYPE`, and `show_gfp_flags()` come from included MM tracing helpers.
- Dependencies: `linux/types.h`, `linux/list.h`, `linux/tracepoint.h`, `trace/events/mmflags.h`; much of the file is gated by `#ifdef CONFIG_COMPACTION`.
- Integration role: exposes compaction control-flow decisions and scan progress, which matters for diagnosing high-order allocation failures and background compaction behavior.
- Risks: event availability depends on `CONFIG_COMPACTION`; field names like `classzone_idx` are preserved in output for ABI reasons even though the source comment says the internal name changed.
- Study notes: the comments explicitly show ABI preservation concerns. This file is useful for studying how tracepoints survive internal renames without breaking userspace.
