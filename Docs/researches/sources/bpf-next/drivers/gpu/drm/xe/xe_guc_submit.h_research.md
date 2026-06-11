# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_submit.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_submit.h`
- Purpose: public interface for GuC submission lifecycle, handlers, snapshot utilities, and VF-specific queue registration.
- Important symbols/configuration: exposes enable/disable/start/stop/pause/reset entry points plus G2H handlers such as `xe_guc_sched_done_handler()` and `xe_guc_exec_queue_reset_handler()`.
- Dependencies/integration: consumed by broader Xe GT/uC code; forward-declares `xe_guc`, `xe_exec_queue`, `drm_printer`.
- Study notes: header is a good map of externally visible GuC submission responsibilities; implementation detail remains in `xe_guc_submit.c`.
