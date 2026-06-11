# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_regs.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_regs.h`
- Purpose: GT register and bitfield catalog for a very large span of hardware generations, including MCR/non-MCR register definitions, PM/RPS, RC6, fault, IRQ, CCS, fuse, and media-GT offsets.
- Important symbols: too many to enumerate; visible high-value groups include MCR selectors (`GEN8_MCR_SELECTOR`, `MTL_MCR_SELECTOR`), fault regs (`GEN8/12/XEHP_RING_FAULT_REG`), PM/RPS regs (`GEN6_RP*`, `GEN6_PM*`), interrupt regs (`GEN11_GT_INTR_*`), GT topology/fuse regs, and `MTL_MEDIA_GSI_BASE`.
- Dependencies/integration: foundational for nearly every GT source file in this subset; mixes `_MMIO` and `MCR_REG` forms to signal steering semantics.
- Risks/study notes: correctness depends on using the right accessor path for MCR vs plain MMIO; register aliases and generation overlaps are common; this file encodes many workaround-related bits and ABI-visible hardware contracts.
