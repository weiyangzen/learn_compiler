# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_axuser_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_axuser_regs.h`
Register offsets for the `ARC_FARM_KDMA_CTX_AXUSER` `AXUSER` block. It exposes the address layout matching the mask file: HB ASID/MMU/order/snoop/QoS settings, reduction and atomic controls, E2E coordinates, and explicit override registers for HB/LB traffic. Dependency is effectively on `arc_farm_kdma_ctx_axuser_masks.h` for field packing semantics. Integration role is per-context AXI metadata programming for KDMA, likely used before submitting DMA work. Risk is mostly semantic drift: the names imply policy bits, but the actual allowable values live in the masks file, not here. Study note: the layout is compact and regular, which makes it a good reference template for similar AXUSER blocks elsewhere in the manifest.
