# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gsc_types.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gsc_types.h`
Purpose: defines the `struct xe_gsc` state container. Important symbols/config: firmware state `fw`, FW private BO, exec queue/workqueue/work item, `work_actions` bits, and nested `proxy` state (`component`, `mutex`, `component_added`, `started`, BO/maps, host buffers). Dependencies/integration: embedded under `xe_gt.uc.gsc`; coordinates `xe_uc_fw`, submission, proxy, and IRQ/work paths. Risks/study: lock split is intentional (`spinlock_t` for action bits, `mutex` for proxy binding/use); most members are raw pointers whose lifetime is managed externally.
