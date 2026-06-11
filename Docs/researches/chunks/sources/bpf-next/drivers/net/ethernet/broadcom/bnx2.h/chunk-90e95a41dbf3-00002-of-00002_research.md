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
