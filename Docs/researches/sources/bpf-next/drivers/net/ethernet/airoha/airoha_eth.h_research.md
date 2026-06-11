# Research: sources/bpf-next/drivers/net/ethernet/airoha/airoha_eth.h

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/airoha/airoha_eth.h`
- Central internal header for the Airoha FE/QDMA/PPE/NPU Ethernet stack: hardware limits, bitfields, queue/flow entry layouts, driver object graphs, and exported helpers used by the implementation files.
- Important symbols: queue sizing (`AIROHA_NUM_TX_RING`, `AIROHA_NUM_RX_RING`, `RX_DSCP_NUM()`), PPE table geometry (`PPE_SRAM_NUM_ENTRIES`, `PPE_DRAM_NUM_ENTRIES`, `PPE_ENTRY_SIZE`), FE/PSE port enums, FOE entry state/type enums, `airoha_queue`, `airoha_qdma`, `airoha_gdm_port`, `airoha_ppe`, `airoha_eth`, and `airoha_flow_table_entry`.
- Dependencies: Linux net/core, reset, DSA, debugfs, NAPI, page-pool, rhashtable/hlist/list, and `linux/soc/airoha/airoha_offload.h`; register access helpers are abstracted through `airoha_rr/wr/rmw` and FE/QDMA wrapper macros.
- Integration role: defines the ABI between FE datapath, PPE offload management, NPU firmware transport, and per-port netdevices; other Airoha source files rely on these exact layouts for DMA buffers, SRAM/DRAM flow entries, and mailbox payload interpretation.
- Risks/study notes: flexible-array unions and raw hardware table layouts make structure size/packing correctness critical; many bitfield meanings are hardware-defined and cross-file coupled to `airoha_regs.h` and NPU firmware behavior.
