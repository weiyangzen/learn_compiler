# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_force_wake_types.h

Source group: `group-001833-8e0bbe90e4a8`
Grouped report: `Docs/researches/groups/group-001833-8e0bbe90e4a8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_force_wake_types.h`
Purpose: raw type/enum definitions for forcewake domains and the top-level forcewake state object. Important symbols: `enum xe_force_wake_domain_id`, `enum xe_force_wake_domains`, `struct xe_force_wake_domain`, `struct xe_force_wake`. Dependencies/integration: register definitions via `xe_reg_defs.h`, spinlock-protected domain state, and fixed-size domain array indexed by enum order. Risks/study notes: `XE_FW_MEDIA` exists as a bit but visible init code mostly instantiates per-VDBOX/VEBOX domains plus render/GSC/GT; consumers should rely on initialized-domain masks, not enum exhaustiveness.
