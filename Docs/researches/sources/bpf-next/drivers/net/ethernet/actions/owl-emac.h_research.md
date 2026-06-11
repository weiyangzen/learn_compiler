# Research: sources/bpf-next/drivers/net/ethernet/actions/owl-emac.h

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/actions/owl-emac.h`
- Purpose: register map, bitfields, descriptor layouts, constants, and private-structure definitions for `owl-emac.c`.
- Important symbols/config: CSR register offsets and masks (`OWL_EMAC_REG_MAC_CSR*`, `OWL_EMAC_BIT_*`, `OWL_EMAC_MSK_*`), descriptor bits for RX/TX ownership/error/state, limits (`OWL_EMAC_RX_RING_SIZE`, `OWL_EMAC_TX_RING_SIZE`, MTU/frame sizes), and structures `owl_emac_ring_desc`, `owl_emac_ring`, `owl_emac_addr_list`, `owl_emac_priv`.
- Dependencies: standard networking types (`ETH_*`, `HZ`, `dma_addr_t`, `phy_interface_t`, `struct napi_struct`, `struct clk_bulk_data`, `struct reset_control`).
- Integration role: acts as the driver ABI between `owl-emac.c` logic and hardware register/descriptor encoding.
- Risks: duplicated macro definition `OWL_EMAC_VAL_MAC_CSR10_OPCODE_WR` appears twice; harmless if identical, but easy to miss during maintenance. Ring indexing assumes power-of-two sizes because `owl_emac_ring_get_next()` uses bitmask wrap.
- Study notes: reading this header first makes the driver easier to follow, especially CSR5/CSR6/CSR7 interrupt and DMA-state handling plus RX/TX descriptor semantics.
