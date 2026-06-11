# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_regs.h`
Address map for the `ARC_FARM_KDMA_CTX` `DMA_CORE_CTX` registers. It mirrors the fields described in the mask header: indexing, control, multidimensional source/destination geometry, offsets/bases, completion writeback, and `COMMIT`. Dependency is tightly coupled to `arc_farm_kdma_ctx_masks.h`, since this file alone cannot tell which bits matter. Integration role is the MMIO landing zone for programming a KDMA transfer context. Risk is mostly operational: ordering of writes likely matters in consuming code, with `COMMIT` appearing as the terminal action. Study note: the structure is almost identical to EDMA core context headers later in the manifest, suggesting shared hardware IP.
