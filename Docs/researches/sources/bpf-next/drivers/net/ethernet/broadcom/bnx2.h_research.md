# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/broadcom/bnx2.h/chunk-90e95a41dbf3-00001-of-00002_research.md` |
| 2 | 262144-332985 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/broadcom/bnx2.h/chunk-90e95a41dbf3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-90e95a41dbf3-00001-of-00002`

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

### Chunk 2: `chunk-90e95a41dbf3-00002-of-00002`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2.h`

This chunk is the lower half of the Broadcom `bnx2` Ethernet driver header. It defines hardware register offsets, bit masks, firmware mailbox layout, PHY/NVRAM constants, ring sizing helpers, and the main software state structures used by the driver.

Important symbols and configuration:

- Register blocks are grouped by hardware engine: `TXP`, `TPAT`, `RXP`, `COM`, `CP`, and `MCP`. Each exposes repeated CPU-control registers such as `*_CPU_MODE`, `*_CPU_STATE`, `*_CPU_EVENT_MASK`, program counter, interrupt vector, debug peek, register file, scratch memory, and queue/FTQ control registers.
- `BNX2_MCP_*` and shared-memory macros define firmware/driver coordination: heartbeat, watchdog, access lock, doorbells, mailbox config, reset state, link status, firmware capabilities, remote PHY state, and iSCSI limits.
- PHY constants cover BCM5706/5708/5709-era copper/SerDes control, MDIX, autonegotiation, over-1G/BAM/CL73 blocks, speed masks, pause capability, and 2.5G support.
- Ring sizing is derived from `PAGE_SHIFT`, capped at 16 KiB via `BNX2_PAGE_BITS`. TX/RX descriptor counts depend on `sizeof(struct bnx2_tx_bd)` and `sizeof(struct bnx2_rx_bd)`.
- Ring index helpers such as `BNX2_NEXT_TX_BD`, `BNX2_NEXT_RX_BD`, `BNX2_TX_RING_IDX`, `BNX2_RX_RING_IDX`, and `BNX2_RX_RING` encode page-boundary skip behavior and descriptor wrapping.
- Context helpers define CID/PCID mailbox address layout: `CTX_SHIFT`, `GET_CID_ADDR`, `PHY_CTX_SHIFT`, `MB_GET_CID_ADDR`, fixed CIDs for TX/RX/RSS/TSS, and maximum CID bounds.
- Software descriptor structures:
  - `struct bnx2_sw_bd`: RX buffer data pointer plus DMA mapping.
  - `struct bnx2_sw_pg`: RX page-frag page plus DMA mapping.
  - `struct bnx2_sw_tx_bd`: TX `sk_buff`, DMA mapping, GSO flag, fragment count.
- `get_l2_fhdr()` derives an `struct l2_fhdr *` from RX buffer data using `PTR_ALIGN`, `BNX2_RX_ALIGN`, and `NET_SKB_PAD`.
- `struct flash_spec` describes NVRAM/flash geometry and behavior flags such as `BNX2_NV_BUFFERED`, `BNX2_NV_TRANSLATE`, and `BNX2_NV_WREN`.
- `struct bnx2_irq`, `struct bnx2_tx_ring_info`, `struct bnx2_rx_ring_info`, `struct bnx2_napi`, and `struct bnx2` define the driver’s central runtime state: MMIO base, PCI/netdev handles, IRQ/MSI-X state, NAPI rings, DMA mappings, PHY state, firmware state, link config, statistics, flash metadata, CNIC integration hooks, and firmware blobs.
- Firmware file ABI structures use big-endian fields: `struct bnx2_fw_file_section`, `struct bnx2_mips_fw_file_entry`, `struct bnx2_rv2p_fw_file_entry`, `struct bnx2_mips_fw_file`, and `struct bnx2_rv2p_fw_file`.

Dependencies visible from this chunk include Linux networking, PCI, DMA mapping, NAPI, firmware loading, endian types, timers/workqueues/spinlocks/mutexes, and optional `BCM_CNIC` support. It also references hardware descriptor/status types not defined in this chunk, including `struct bnx2_tx_bd`, `struct bnx2_rx_bd`, `struct l2_fhdr`, `struct status_block`, `struct status_block_msix`, and `struct statistics_block`.

Integration role: this header is the ABI map between the C driver and the BNX2 device/firmware. The `.c` implementation is expected to use these constants for MMIO access through `BNX2_RD`, `BNX2_WR`, `BNX2_WR16`, descriptor-ring allocation, firmware upload, PHY management, shared-memory mailbox commands, interrupt setup, RX/TX fast paths, and reset/link negotiation.

Risks and sharp edges:

- Register and mailbox constants are magic hardware ABI values; mistakes can cause hangs, bad firmware synchronization, or device reset failures.
- Ring macros rely on power-of-two descriptor counts and page-size-derived masks. Changing descriptor structs or page assumptions can silently alter ring behavior.
- `BNX2_RX_RING_IDX(x)` and `BNX2_RX_PG_RING_IDX(x)` depend on a visible `bp` variable, so they are context-sensitive macros rather than pure helpers.
- `get_l2_fhdr()` assumes RX buffer alignment and layout; wrong buffer sizing or alignment would corrupt header interpretation.
- Optional `BCM_CNIC` fields alter structure layout and minimum MSI-X vector counts.
- The visible macro `#define BNX2_SHARED_HW_CFG POWER_CONSUMED 0x00000038` appears malformed compared with surrounding naming style.
- Several reset-type macros refer to names like `DRV_MSG_CODE`, `DRV_MSG_CODE_RESET`, and `DRV_MSG_CODE_WOL`, while the visible driver message macros are prefixed `BNX2_DRV_MSG_CODE_*`; this is a visible consistency risk unless aliases exist outside the chunk.

Study notes: read this file as a hardware contract first, not as ordinary application configuration. The repeated CPU-engine register blocks show the chip contains multiple embedded processors. The main `struct bnx2` layout deliberately places TX/NAPI hot-path fields first, then slower control-plane state. Firmware synchronization is mailbox-driven and sequence-based, with periodic driver pulse semantics and explicit timeout constants.
