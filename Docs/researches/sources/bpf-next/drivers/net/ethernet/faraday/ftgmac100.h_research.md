# Research: sources/bpf-next/drivers/net/ethernet/faraday/ftgmac100.h

Source group: `group-002448-69575bfadf47`
Grouped report: `Docs/researches/groups/group-002448-69575bfadf47_research.md`

## `sources/bpf-next/drivers/net/ethernet/faraday/ftgmac100.h`
- Purpose: register map, interrupt bits, MAC/PHY control bits, and DMA descriptor layout for FTGMAC100.
- Important symbols: all MMIO offsets, interrupt classes (`FTGMAC100_INT_BAD`, `FTGMAC100_INT_RXTX`, `FTGMAC100_INT_ALL`), MAC control bits, PHY control/data helpers, flow-control encoding, and the 16-byte-aligned TX/RX descriptor structs with their ownership/status fields.
- Dependencies: directly consumed by `ftgmac100.c`; defines the ABI between driver and hardware DMA engine.
- Integration role: enables the driver’s ring logic, checksum/VLAN offload interpretation, interrupt management, and SoC-specific EOR handling.
- Study notes: descriptor semantics are central. RX readiness is `FTGMAC100_RXDES0_RXPKT_RDY`; TX ownership is `FTGMAC100_TXDES0_TXDMA_OWN`; checksum/vlan status lives in descriptor word 1 on both paths. The file also exposes the AST2600-specific `FTGMAC100_TM_DEFAULT` workaround constant.
