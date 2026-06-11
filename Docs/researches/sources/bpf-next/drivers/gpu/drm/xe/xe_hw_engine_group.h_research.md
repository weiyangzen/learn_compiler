# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_group.h

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_engine_group.h`
- Purpose: public API for hardware-engine group setup and execution-mode coordination.
- Important symbols/configuration: add/del exec queue, get/put mode lock pair, mode inference, async resume helper.
- Dependencies/integration: used by exec submission paths that need mutual exclusion between LR and DMA-fence execution styles.
- Study notes: `get_mode()` is annotated as acquiring the group semaphore and must be paired with `put()`.
