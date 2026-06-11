# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_types.h

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_types.h`
- Defines the central `struct xe_gt`, including topology (`fuse_topo`), steering, MMIO, power, engines, microcontroller state, and user-visible engine availability.
- Topology-relevant constants and types live here: `XE_MAX_DSS_FUSE_*`, `XE_MAX_EU_FUSE_*`, `XE_MAX_L3_BANK_MASK_BITS`, bitmap typedefs, `enum xe_gt_type`, `enum xe_gt_eu_type`, and `enum xe_steering_type`.
- Integration role is foundational: nearly every GT/GuC/engine path depends on this layout. Study notes: `gt_to_tile()`/`gt_to_xe()` are pervasive helpers, and many later modules assume `fuse_topo`, `steering_dss_per_grp`, `default_lrc`, and `uc.guc` are valid/populated in specific init phases.
