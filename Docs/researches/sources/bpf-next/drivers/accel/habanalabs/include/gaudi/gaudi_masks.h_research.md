# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_masks.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_masks.h`
- Purpose: hand-written field/mask composition helpers and status predicates for Gaudi register programming.
- Important symbols/config: includes `asic_reg/gaudi_regs.h`; QMAN enable/protection/error macros for PCI DMA, HBM DMA, TPC, MME, NIC using `FIELD_PREP`; reset bit masks and shift definitions across low/high reset registers; CPU reset control masks; idle-check helpers `IS_QM_IDLE`, `IS_DMA_IDLE`, `IS_TPC_IDLE`, `IS_MME_IDLE`; `enum axi_id`; RAZWI initiator encoding macros and many precomputed initiator XY locations; miscellaneous masks for MMU capture, PCIe FLR, sync manager monitor fields, fence status, AXI/protection overrides.
- Dependencies: heavy dependency on generated register field macros from `gaudi_regs.h` plus kernel bit helpers like `BIT_MASK`, `GENMASK`, `FIELD_PREP`.
- Integration role: this is the driver’s convenience layer for constructing correct register values and interpreting state without open-coding bit math everywhere.
- Risks: these macros embed assumptions from specific engine instances (`DMA0_*`, `TPC0_*`, `MME0_*`, `NIC0_QM0_*`) and rely on layout uniformity across engines; misuse across non-uniform blocks would be subtle. Macro complexity also makes debugging expansions harder.
- Study notes: the file mixes three categories: value constructors, topology/reset description, and status-decoding helpers; the RAZWI encoding section is especially useful for tracing fault-origin IDs.
