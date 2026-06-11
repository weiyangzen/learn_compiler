# Research: sources/bpf-next/drivers/iommu/intel/trace.h

Source group: `group-002051-c902619c3788`
Grouped report: `Docs/researches/groups/group-002051-c902619c3788_research.md`

## `sources/bpf-next/drivers/iommu/intel/trace.h`
Purpose: Defines trace events for queued invalidation, PRQ reports, and cache-tag lifecycle/flushes.

Important symbols/configuration: `TRACE_EVENT(qi_submit)`, `TRACE_EVENT(prq_report)`, `DECLARE_EVENT_CLASS(cache_tag_log/cache_tag_flush)`, and derived events `cache_tag_assign`, `cache_tag_unassign`, `cache_tag_flush_range`, `cache_tag_flush_range_np`.

Dependencies/integration/risks/study notes: Depends on `iommu.h` types and helper formatting like `decode_prq_descriptor()`. Valuable for runtime study because it exposes hardware-facing descriptors, PASID/domain/tag metadata, and flush ranges. Risk is mostly observability overhead or stale formatting if descriptor encodings evolve.
