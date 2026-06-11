# Research: sources/bpf-next/drivers/net/ethernet/airoha/airoha_regs.h

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_regs.h`
- Register and bitfield catalog for Airoha FE, PPE, GDM/CDM, multicast, update memory, QDMA, TRTCM, and descriptor formats.
- Important symbols: FE/PPE/QDMA register bases and masks, interrupt bank macros (`REG_INT_STATUS/ENABLE`, `INT_RX*`, `INT_TX_MASK`), PPE SRAM/DRAM control bits, QDMA descriptor message fields, and `struct airoha_qdma_desc` / `struct airoha_qdma_fwd_desc`.
- Dependencies: only `<linux/types.h>`, but semantically shared by all Airoha implementation files and by the structure/enum definitions in `airoha_eth.h`.
- Integration role: hardware contract layer for MMIO programming and DMA descriptor interpretation; without this file, the rest of the driver has no register-level meaning.
- Risks/study notes: many macros embed nontrivial address selection logic based on queue or PPE index; mistakes here silently corrupt unrelated blocks; descriptor bit definitions are effectively ABI with firmware/hardware engines.
