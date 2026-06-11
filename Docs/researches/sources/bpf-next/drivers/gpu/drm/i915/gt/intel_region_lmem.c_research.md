# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_region_lmem.c

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_region_lmem.c`
- Purpose: discovers, optionally resizes, reserves, maps, and exposes discrete local memory as an `intel_memory_region`.
- Important symbols/configuration: `_resize_bar()`, `i915_resize_lmem_bar()`, `region_lmem_init/release()`, `reserve_lowmem_region()`, `setup_lmem()`, `intel_gt_setup_lmem()`. LMEM sizing depends on Flat CCS registers or `GEN6_GSMBASE`; page size depends on `HAS_64K_PAGES`.
- Dependencies/integration: uses PCI resizable BAR support, runtime PM/forcewake around BAR resize, memory-region/TTM helpers, MCR reads for tile address ranges and CCS base, and GEM region ops.
- Risks/study notes: BAR resizing is platform/firmware dependent and temporarily disables PCI memory decoding. Flat CCS changes visible usable LMEM size, and low-memory reservations on DG1 must not overlap legacy areas.
