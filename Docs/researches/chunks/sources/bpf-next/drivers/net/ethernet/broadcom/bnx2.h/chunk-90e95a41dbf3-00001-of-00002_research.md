## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2.h`

Partial view of the QLogic/Broadcom `bnx2` Ethernet driver hardware interface header. This chunk is almost entirely generated hardware ABI: DMA descriptor layouts, status/statistics blocks, frame headers, context offsets, PCI/GRC/MMIO register addresses, and bit masks for NIC subsystems.

**Purpose:**  
Defines the constants and C structs the driver uses to communicate with bnx2 hardware. The visible code is not algorithmic; it is a register map and memory-layout contract. It covers TX/RX buffer descriptors, status blocks, statistics, L2 receive metadata, PCI config windows, miscellaneous/reset/clock/NVM/DMA/context/EMAC/RPM/RBUF/RV2P/MQ/TBDR/TBDC/TDMA/HC registers, and many bitfield masks.

**Important symbols and layouts:**

- `struct bnx2_tx_bd`: TX buffer descriptor with high/low DMA address words, MSS/byte count field, VLAN tag/flags field. Flags include checksum offload, VLAN tagging, coalescing, CRC suppression, start/end, SNAP, and LSO.
- `struct bnx2_rx_bd`: RX buffer descriptor with DMA address, length, and flags such as `START`, `END`, `DUMMY`, `NOPUSH`.
- `BNX2_RX_ALIGN` is `16`; `BNX2_RX_OFFSET` is `sizeof(struct l2_fhdr) + 2`.
- `struct status_block` and `struct status_block_msix`: host-visible completion/consumer index blocks. Layout changes under `__BIG_ENDIAN` vs `__LITTLE_ENDIAN`, so field order is part of the hardware ABI.
- `struct statistics_block`: fixed statistics DMA block containing MIB-style counters and firmware/drop counters.
- `struct l2_fhdr`: receive frame header with status/error bits, RSS hash, packet length, VLAN tag, and checksum fields. It also has endian-dependent field ordering.
- `BNX2_L2CTX_*`: L2 context and BD-chain context offsets and helper macros for status block numbering.
- Large register groups:
  - `BNX2_PCICFG_*`, `BNX2_PCI_*`: PCI config, MSI/MSI-X, windowing, power management, VPD, PCIe capability fields.
  - `BNX2_MISC_*`: global reset, enable/disable bits, clocks, SPIO/PPIO, SMBus/ASF, parity, BIST, OTP, PLL, hardware straps.
  - `BNX2_NVM_*`: flash/NVM command, status, SPI/EEPROM config, software arbitration, access enable, reconfiguration.
  - `BNX2_DMA_*`: DMA engine command/config/status, read/write master attributes, arbitration, tag RAM, channel statistics, fuse controls.
  - `BNX2_CTX_*`: context memory/cache/page-table/lock/CAM controls and status.
  - `BNX2_EMAC_*`: MAC mode/status, LED, MAC filters, MTU, SERDES, MDIO, TX/RX modes, statistics, debug state.
  - `BNX2_RPM_*`: receive parser/match rules, VLAN matching, RSS-related parsing, programmable IPv6 extension recognition, ACPI/WOL pattern support.
  - `BNX2_RLUP_RSS_*`: visible RSS config/command/data registers.
  - `BNX2_RBUF_*`: receive buffer allocation/free/config thresholds; includes MTU-derived trip-point macros.
  - `BNX2_RV2P_*`: embedded processor control, instruction access, queues, FTQ controls.
  - `BNX2_MQ_*`: mailbox queue command/config/enqueue/mapping.
  - `BNX2_TBDR_*`, `BNX2_TBDC_*`, `BNX2_TDMA_*`: TX BD read/cache/DMA engine controls and debug/status registers.
  - `BNX2_HC_*`: host coalescing, status/statistics DMA addresses, interrupt moderation timers, status-block configuration, MSI-X vector bits, statistic selector registers.

**Dependencies:**  
The visible header assumes Linux kernel integer typedefs such as `u8`, `u16`, and `u32`, plus compile-time endian symbols `__BIG_ENDIAN` / `__LITTLE_ENDIAN`. It has no includes in this chunk, so those types and endian macros must be provided by surrounding kernel headers before or through users of this header.

**Integration role:**  
This file is the low-level contract between the bnx2 driver and the NIC hardware/firmware. Driver code will use these constants to program MMIO registers, build DMA descriptor rings, interpret completion/status blocks, collect statistics, configure interrupts/coalescing, initialize/reset hardware blocks, access NVM, and manage RX/TX datapath behavior. The generated comment warns not to manually modify hardware definitions.

**Risks and sharp edges:**

- Struct layout is hardware ABI. Reordering fields, changing types, adding padding, or ignoring endian-specific ordering can break DMA-visible data.
- Many masks use `1L`/`0xffffffffL`; width assumptions matter across C integer promotion and architecture word size.
- Several names have TE/XI variants sharing bit positions or redefining semantics for different chip revisions. Callers must select the right variant for the detected device.
- Some macros compute thresholds from `mtu`, e.g. `BNX2_RBUF_CONFIG*_VAL(mtu)`. These assume sensible MTU ranges; underflow or unexpected MTU values could produce invalid register fields.
- The chunk ends mid-definition at `#define BNX2_HC_TX_TICKS_OFF (BNX2...`, so host-coalescing offset definitions are incomplete in this provided view.

**Study notes:**  
Read this file as a hardware map, not normal application code. The most important conceptual split is descriptor/status-memory ABI versus MMIO register programming. For driver flow, start with TX/RX descriptors and status blocks, then host coalescing interrupt registers, then EMAC/RPM/RBUF datapath configuration, and finally reset/NVM/DMA/context support blocks. The repeated FTQ and debug register patterns show many internal hardware engines expose similar queue command/control interfaces.
