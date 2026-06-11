# Research: sources/bpf-next/drivers/net/ethernet/broadcom/tg3.h

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/tg3.h`
- Purpose: primary hardware contract for the Broadcom `tg3` driver: PCI IDs, MMIO register map, mailbox layout, descriptor formats, SRAM/NVRAM/OTP layouts, PHY register definitions, firmware handshakes, and the driver’s core in-memory state structs.
- Key symbols/config: `TG3PCI_*` IDs and chip revisions; large register families like `MAC_*`, `HOSTCC_*`, `RDMAC_*`, `WDMAC_*`, `GRC_*`, `NVRAM_*`, `TG3_APE_*`; descriptor/ABI structs `tg3_tx_buffer_desc`, `tg3_rx_buffer_desc`, `tg3_ext_rx_buffer_desc`, `tg3_hw_status`, `tg3_hw_stats`; runtime state via `enum TG3_FLAGS`, `struct tg3_napi`, and `struct tg3`.
- Dependencies/integration: relies on kernel networking and PCI/DMA/PTP types visible in the struct fields (`struct net_device`, `struct pci_dev`, `struct napi_struct`, `struct sk_buff`, `dma_addr_t`, `struct ptp_clock_info`, `struct mii_bus`); intended to be shared by the `tg3` implementation as a strict software/hardware ABI.
- Risks/study notes: this file is generation-heavy and bit-accurate, so chip-specific aliases and reused bit values matter; several structs are endian-sensitive with `#ifdef __BIG_ENDIAN`; many behaviors are driven by cached flags in `tg3_flags`; study descriptor rings, mailbox indices, `GRC_MODE` send-ring mode comments, and APE/NVRAM handshakes first, since they define most control/data-plane interactions.
