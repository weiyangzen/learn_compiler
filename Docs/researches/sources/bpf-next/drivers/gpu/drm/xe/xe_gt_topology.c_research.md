# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_topology.c

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_topology.c`
- Initializes GT fuse-derived topology in `gt->fuse_topo`: `load_dss_mask()`, `load_eu_mask()`, and `load_l3_bank_mask()` read MMIO fuse registers and normalize them into bitmaps used elsewhere by the driver.
- The core compatibility logic is heavily platform/version-gated: pre-`Xe_HP` EU bits are inverted, SIMD8 vs SIMD16 encoding changes by `GRAPHICS_VERx100`, and L3 bank layout is rebuilt by `gen_l3_mask_from_pattern()` across several platform-specific fuse formats (`PVC`, `DG2`, Xe2/Xe3 branches).
- Integration points are `xe_gt_topology_init()`, `xe_gt_topology_dump()`, `xe_gt_topology_has_dss_in_quadrant()`, and helpers queried by steering/scheduling code; main risks are ABI-sensitive L3 reporting, many version branches, and assumptions that `gt->info.num_*_fuse_regs` match the static register arrays.
