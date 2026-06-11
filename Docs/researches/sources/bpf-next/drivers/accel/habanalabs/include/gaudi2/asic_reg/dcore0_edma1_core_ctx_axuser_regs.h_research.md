# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma1_core_ctx_axuser_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma1_core_ctx_axuser_regs.h`
Address-only AXUSER context map for `DCORE0_EDMA1_CORE_CTX_AXUSER`. It is the EDMA1-instance analogue of the EDMA0/KDMA AXUSER context blocks, exposing ASID, MMU/order/snoop policy, QoS, atomic/reduction, E2E coordinate, and override registers. Dependency is on shared AXUSER bit encodings not repeated here. Integration role is per-context AXI metadata programming for EDMA1. Risk is mainly instance confusion: names differ only by engine index and base address.
