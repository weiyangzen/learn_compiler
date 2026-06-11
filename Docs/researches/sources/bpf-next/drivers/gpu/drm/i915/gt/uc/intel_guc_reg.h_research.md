# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_reg.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_reg.h`
- Purpose: MMIO register/bits definition header for GuC/HuC interaction, including status, scratch, DMA, doorbells, shim control, interrupts, and related helper structs.
- Important symbols/config: `GUC_STATUS`, `SOFT_SCRATCH`, `UOS_RSA_SCRATCH`, DMA registers/flags, CT/doorbell-enabling registers, interrupt-vector bits, and packed `struct guc_doorbell_info`.
- Dependencies/integration: used by firmware upload, interrupt routing, doorbell/CT setup, and low-level transport; all values here are hardware ABI, not driver policy.
- Risks/study notes: this header is a hardware contract; bit shifts/masks must match silicon exactly, and many fields are later decoded in logging/error paths.
