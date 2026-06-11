# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_masks.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_masks.h`
Bitfield definitions for the top-level `ARC_FARM_KDMA` DMA core. It covers enable/halt/flush, protection, clock gating, global read policy, HBW/LBW outstanding limits and cache attributes, read/write rate limiters, write-completion path, error handling, live status, power-loopback status, debug counters, local bus base settings, E2E credit config, L2H compare/mask registers, and idle indication masking. Important symbols include `ERR_CAUSE_*`, `STS0_BUSY`, `DBG_STS_*`, and the rate-limiter enable/timeout/saturation triplets. Dependency is on the matching regs header for addresses. Integration role is the control/status plane for the KDMA engine itself, distinct from per-transfer context. Risks include duplicated symbol stems (`DBG_APB_ENABLER` and `APB_ENABLER` both exist) and similar HBW/LBW register families that are easy to mix up.
