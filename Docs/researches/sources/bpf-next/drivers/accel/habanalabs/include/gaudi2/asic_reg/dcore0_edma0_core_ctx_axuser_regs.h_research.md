# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_ctx_axuser_regs.h

Source group: `group-001001-34fcbb936350`
Grouped report: `Docs/researches/groups/group-001001-34fcbb936350_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_ctx_axuser_regs.h`
Per-context AXUSER register addresses for `DCORE0_EDMA0_CORE_CTX_AXUSER`. It is structurally the same as the earlier KDMA AXUSER block: HB ASID/order/snoop/QoS, reduction/atomic fields, E2E coordinates, and override registers for HB/LB traffic. Dependency is implicit on a shared AXUSER mask schema; no dedicated EDMA0 AXUSER mask file is in this prompt, so visible semantics must be borrowed carefully from similarly named AXUSER mask headers only if a consumer already knows the IP is shared. Integration role is EDMA0 context-side AXI metadata programming. Risk: this file provides no bit encodings locally.
