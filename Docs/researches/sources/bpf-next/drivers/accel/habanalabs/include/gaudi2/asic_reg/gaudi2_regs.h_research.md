# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h

Source group: `group-001004-d15ef76d11b2`
Grouped report: `Docs/researches/groups/group-001004-d15ef76d11b2_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/gaudi2_regs.h`
Purpose: top-level Gaudi2 register-aggregation header for the HabanaLabs driver. It centralizes hundreds of auto-generated block headers plus a smaller hand-written layer of derived offsets and cross-instance stride macros.

Important symbols/configuration: includes block-specific `*_regs.h` and `*_masks.h` files; defines fixed MMIO constants like `mmGIC_DISTRIBUTOR__5_GICD_SETSPI_NSR`; derives reusable strides such as `DCORE_OFFSET`, `PDMA_OFFSET`, `NIC_OFFSET`, `ARC_FARM_OFFSET`; derives per-block field offsets for TPC, MME, DMA/QM, MMU/STLB, RTR/RAZWI, VDEC bridge, and NIC UMR/QM addressing.

Dependencies: entirely depends on included auto-generated register base headers and mask headers. Many derived macros assume naming/spacing consistency across repeated hardware instances, e.g. `mmDCORE1_* - mmDCORE0_*`.

Integration role: this is the practical entry point higher-level Gaudi2 driver code would include when programming multiple engines with shared helper logic. It enables generic code to compute “same register on another instance” via deltas instead of hardcoding every block.

Risks: correctness hinges on generator stability and instance layout symmetry; a renamed or irregular register immediately breaks stride math silently. Mixed hand-written and generated content means manual review is needed after ASIC spec churn. Some macros encode base-relative offsets from one exemplar block, so reuse assumes all sibling blocks are register-compatible.

Study notes: pay attention to the distinction between absolute MMIO addresses (`mm...`) and base-relative offsets (`..._OFFSET`). The RAZWI/RTR and MMU/STLB helpers are especially integration-relevant because they translate raw register maps into reusable fault-handling logic.
