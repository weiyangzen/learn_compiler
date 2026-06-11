# Research: sources/bpf-next/include/drm/drm_util.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_util.h`
Purpose: small internal utility header for shared DRM helpers/macros. Important symbols: `EXPORT_SYMBOL_FOR_TESTS_ONLY()` conditional export and deprecated `drm_can_sleep()`. Dependencies: interrupt/kgdb/preempt/smp utility headers. Integration role: mostly build/config glue; `drm_can_sleep()` is explicitly discouraged because atomic-context detection is unreliable. Study notes: this header signals cleanup debt more than reusable functionality.
