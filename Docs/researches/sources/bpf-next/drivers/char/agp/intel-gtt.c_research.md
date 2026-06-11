# Research: sources/bpf-next/drivers/char/agp/intel-gtt.c

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/agp/intel-gtt.c`
- Purpose: Intel Graphics Translation Table driver masquerading as AGP for older userspace; also exposes shared GMCH/GTT services used by DRM/i915-style code.
- Important symbols: `struct intel_gtt_driver` and global `intel_private`; setup/cleanup for gen1/gen2/i9xx/G33/G4x/Ironlake; exported APIs `intel_gmch_probe()`, `intel_gmch_enable_gtt()`, `intel_gmch_gtt_insert_page()`, `intel_gmch_gtt_insert_sg_entries()`, `intel_gmch_gtt_clear_range()`, `intel_gmch_remove()`.
- Dependencies: PCI/MMIO register access, DMA API and Intel IOMMU-aware mapping, AGP core helpers, `intel-agp.h` constants, and `drm/intel/intel-gtt.h`.
- Integration role: serves two consumers: fake-AGP bridge registration for early integrated graphics and direct GTT management for other Intel graphics code. It is the bridge between legacy AGP APIs and Intel integrated graphics memory translation hardware.
- Risks: large amount of generation-specific branching and global singleton state (`intel_private`) makes reentrancy/multi-device support limited; suspend/resume correctness depends on saved `PGETBL` and scratch page state; VT-d/DMA paths are subtle; visible `DBG("try unmapping %lu pages\n", (unsigned long)mem->page_count);` references undefined `mem`, which is at least a latent compile/debug hazard depending on `DBG`.
- Study notes: follow `intel_gmch_probe()` first, then `intel_gtt_init()`, then the fake-AGP insert/remove paths; distinguish GTT “mappable entries” from total entries and BIOS-stolen memory from runtime-mapped pages.
