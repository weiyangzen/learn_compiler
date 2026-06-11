# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_mcr.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_mcr.c`
Purpose: platform-specific support for multicast/replicated (MCR) MMIO register steering, including steering-table selection, non-terminated target discovery, and synchronized read/write helpers. Important symbols/config: the many `*_steering_table[]` ranges, `xe_gt_mcr_init_early()`, `xe_gt_mcr_init()`, `xe_gt_mcr_get_nonterminated_steering()`, `mcr_lock()/mcr_unlock()`, `rw_with_mcr_steering()`, `xe_gt_mcr_unicast_read*_write()`, and implicit-default programming in `xe_gt_mcr_set_implicit_defaults()`. Dependencies/integration: depends on platform/GT topology, fuse masks, GuC hwconfig lookup, MMIO semaphore rules, and is consumed by GT init plus any code needing safe MCR access. Risks/study: hardcoded range tables and platform branches are a major maintenance hotspot, wrong steering can silently return zero or drop writes due to terminated instances, and VF explicitly does not support MCR access.
