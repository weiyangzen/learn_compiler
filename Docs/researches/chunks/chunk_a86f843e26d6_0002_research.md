# Chunk Research: chunk_a86f843e26d6_0002

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnx2.h`
Line range: 5629-7465

## Scope Summary

This chunk is the tail of `bnx2.h`. It finishes the hardware register map for several on-chip processors, defines PHY/shared-memory constants, describes software ring and adapter state, and declares firmware file layout structures used by `bnx2.c` to validate and load external firmware blobs. It ends with shared-memory mailbox definitions and the header guard close.

## APIs And Macros

- Lines 5629-5963 define register offsets and bit fields for TXP, TPAT, and RXP processor blocks. Each block has the same CPU-control vocabulary: `*_CPU_MODE`, `*_CPU_STATE`, `*_CPU_EVENT_MASK`, program counter, instruction/data access, interrupt, breakpoint, debug-vector, last-branch, register-file, fast-transfer queue command/control, and scratch regions. RXP additionally exposes PFE controls, CFTQ/FTQ queues, RSS scratch table location, and RSS table size.
- Lines 5970-6253 define COM and CP processor blocks, checksum error registers, queue controls, scratch bases, and firmware scratch offsets such as `BNX2_FW_RX_LOW_LATENCY`, `BNX2_FW_RX_DROP_COUNT`, and `BNX2_FW_MAX_ISCSI_CONN`.
- Lines 6259-6405 define MCP control, attention, heartbeat, watchdog, access-lock, mailbox, doorbell, CPU debug/control, MCP queue, ROM/scratch bases, and chip-specific MCP state addresses. These are read by diagnostics and firmware synchronization paths in `bnx2.c`.
- Lines 6407-6415 define the shared-memory header signature and address slots rooted at `BNX2_MCP_SCRATCH`.
- Lines 6417-6535 define multicast hash count, PHY identity helpers, Broadcom SerDes/MII register pages and bit fields, and Ethernet frame-size limits.
- Lines 6537-6617 define RX copy threshold, default misc-enable mask, unicast filter bounds, DMA channel counts, page-size-limited ring sizes, descriptor count/ring index helpers, context-ID address transforms, and fixed TX/RX CID assignments.
- Lines 6623-6647 declare software descriptor wrappers: `struct bnx2_sw_bd`, `struct bnx2_sw_pg`, and `struct bnx2_sw_tx_bd`.
- Lines 6631-6634 define `get_l2_fhdr(u8 *data)`, an inline helper that aligns the RX data buffer to `BNX2_RX_ALIGN`, skips `NET_SKB_PAD`, and returns the firmware L2 header pointer.
- Lines 6649-6653 define allocation-size macros for software and hardware descriptor rings.
- Lines 6655-6685 define NVRAM/flash page geometry and timeout constants for several flash types.
- Lines 6688-6710 define flash strapping masks and `struct flash_spec`, including flags `BNX2_NV_BUFFERED`, `BNX2_NV_TRANSLATE`, and `BNX2_NV_WREN`.
- Lines 6712-6726 define MSI-X vector limits and `struct bnx2_irq`.
- Lines 6728-6783 define `struct bnx2_tx_ring_info`, `struct bnx2_rx_ring_info`, and `struct bnx2_napi`, tying per-NAPI status blocks, hardware consumer pointers, RX/TX software rings, descriptor rings, and DMA mappings together.
- Lines 6785-7004 define the central `struct bnx2` adapter state. Visible fields cover MMIO view, netdev/PCI handles, interrupt semaphore, feature flags, NAPI array, RX/TX sizing, optional CNIC hooks, timer/reset work, PHY locks and flags, MII/link state, chip identity helpers, firmware mailbox sequences, coalescing parameters, DMA-backed status/stat/context blocks, link settings, shared-memory base, firmware version, PCI capability offsets, flash info, IRQ table, ring counts, LED state, optional CNIC data, and cached firmware pointers.
- Lines 7006-7013 define raw MMIO access macros `BNX2_RD`, `BNX2_WR`, and `BNX2_WR16` against `bp->regview`.
- Lines 7015-7032 define `struct cpu_reg`, a table format for CPU loader code to know each processor's mode/state/register/scratch/MIPS-view addresses.
- Lines 7034-7063 define big-endian firmware file headers for MIPS and RV2P firmware blobs.
- Lines 7065-7070 define RV2P fixup index/page-size values and RV2P processor IDs.
- Lines 7073-7455 define firmware-driver mailbox timing, driver message codes, firmware ack/status bits, link status encoding, pulse mailbox, set-link argument bits, device/shared/port feature offsets, boot-agent/WOL/VLAN/iSCSI fields, bootcode reset/state/condition/debug constants, firmware capability flags, remote PHY status offsets, and host-view shared-memory base.
- Lines 7457-7463 define `DP_SHMEM_LINE(bp, offset)`, a diagnostic macro that logs four adjacent shared-memory words using `bnx2_shmem_rd()`.

## Control Flow Visible In This Chunk

This header does not implement top-level runtime functions, but it defines the control contracts used by the driver implementation:

- Descriptor producer/consumer control is encoded by `BNX2_NEXT_TX_BD`, `BNX2_NEXT_RX_BD`, and the ring index macros. The "next" macros skip one descriptor at the page boundary so the hardware/software ring layout can reserve or avoid boundary entries. The RX ring index macros depend on an in-scope variable named `bp`, so they are only safe in functions that use that conventional adapter pointer.
- Firmware loading control is data-driven through `struct cpu_reg`, `struct bnx2_mips_fw_file`, and `struct bnx2_rv2p_fw_file`. `bnx2.c` validates firmware sections, loads RV2P processors, halts each MIPS-like CPU, writes text/data/rodata to scratch offsets derived from `spad_base` and `mips_view_base`, sets the program counter, and releases halt.
- Firmware/driver synchronization control is represented by `BNX2_DRV_MB`, `BNX2_FW_MB`, message-code/data/sequence masks, ack timeout constants, and status masks. `bnx2_fw_sync()` increments `bp->fw_wr_seq`, writes the driver mailbox, polls firmware ack bits, and on timeout rewrites the driver mailbox with `BNX2_DRV_MSG_CODE_FW_TIMEOUT`.
- Link reporting control flows through `BNX2_LINK_STATUS` bits. The driver writes link-up/down, speed, autoneg, pause, parallel-detect, SerDes, and heartbeat-expired state for firmware and later reads the same layout to update software link state.
- Diagnostics use the MCP CPU registers, bootcode state offsets, and `DP_SHMEM_LINE()` to dump firmware/MCP state when firmware synchronization fails.
- NVRAM control depends on `struct flash_spec` and its flags. The implementation uses these flags to decide whether to enable write-enable commands, translate buffered flash addresses, and handle buffered versus non-buffered erase/write paths.

## State And Data Model

- Hardware state is represented almost entirely as numeric register offsets and bit masks. The blocks are grouped by hardware engine: TXP, TPAT, RXP, COM, CP, MCP, PHY, shared memory, bootcode state, and firmware capability areas.
- Per-packet software state is split between hardware descriptor rings (`struct bnx2_tx_bd`, `struct bnx2_rx_bd`, defined earlier in the file) and software sidecars in this chunk. RX buffers track aligned data pointers or page pointers plus DMA mappings; TX buffers track `sk_buff`, DMA mapping, GSO state, and fragment count.
- Per-queue state lives in `struct bnx2_tx_ring_info` and `struct bnx2_rx_ring_info`, including producer/consumer indices, mailbox/register addresses, descriptor memory, software buffer arrays, and DMA addresses.
- Per-interrupt/NAPI state lives in `struct bnx2_napi`, including a union for MSI versus MSI-X status block formats, hardware consumer pointers, interrupt number, optional CNIC tag/presence, and embedded RX/TX ring state.
- Adapter-wide state lives in `struct bnx2`. The beginning of the struct is intentionally performance-sensitive, grouping `regview`, device pointers, interrupt semaphore, flags, NAPI rings, and hot RX/TX sizing before slower-path configuration and firmware state.
- Firmware blob state is split between cached Linux firmware handles in `struct bnx2` and big-endian on-disk structures in this chunk. Consumers must convert fields with `be32_to_cpu()`.
- Shared-memory mailbox state uses `bp->shmem_base` plus offsets in this chunk; the helper functions in `bnx2.c` read/write through PCI config register-window access, not through direct C structure overlays.

## Dependencies

- This chunk depends on earlier declarations in `bnx2.h`: descriptor structs (`struct bnx2_tx_bd`, `struct bnx2_rx_bd`), status/statistics block structs, `struct l2_fhdr`, and many register constants used by masks such as `BNX2_NVM_CFG1_*`.
- It depends on Linux networking and PCI types/macros: `struct net_device`, `struct pci_dev`, `struct napi_struct`, `struct sk_buff`, `struct page`, `dma_addr_t`, `atomic_t`, `spinlock_t`, `struct timer_list`, `struct work_struct`, `irq_handler_t`, `IFNAMSIZ`, `ETH_ZLEN`, `ETH_HLEN`, `ETH_DATA_LEN`, `NET_SKB_PAD`, `PAGE_SHIFT`, `HZ`, `readl`, `writel`, `writew`, `PTR_ALIGN`, `DEFINE_DMA_UNMAP_ADDR`, and endian types such as `__be32`.
- Optional CNIC integration is gated by `BCM_CNIC` and depends on `struct cnic_ops`, `struct cnic_eth_dev`, RCU pointer annotations, and a CNIC probe callback.
- Runtime consumers in `bnx2.c` include PHY setup/link code, multicast/unicast filter programming, RX/TX interrupt handling, firmware request/validation/loading, NVRAM access, chip reset, diagnostics, power management, ring allocation/free, and ethtool operations.

## Risks And Edge Cases

- The ring wrap macros intentionally skip from the last descriptor in a page to `x + 2`. Any caller that assumes a simple modulo increment can corrupt descriptor accounting or overwrite boundary entries.
- `BNX2_RX_RING_IDX(x)` and `BNX2_RX_PG_RING_IDX(x)` implicitly reference `bp`. They are fragile outside functions that have a correctly typed and initialized `struct bnx2 *bp` in scope.
- `BNX2_PAGE_BITS` caps ring page size at 16 KiB even when the CPU page size is larger. Descriptor count and RV2P page-size fixups are derived from that capped size, so changing it affects both host rings and firmware instruction patching.
- `get_l2_fhdr()` relies on RX data buffers being allocated with enough headroom for alignment plus `NET_SKB_PAD`. Callers in RX allocation and receive paths use it to prefetch and to reserve skb headroom; a mismatch would move the hardware L2 header interpretation.
- Firmware file structures are packed by ordinary C struct layout, not explicitly annotated in this chunk. The loader checks only minimum firmware size and section offset/length constraints; compatibility depends on the firmware blob matching this exact big-endian layout.
- `DP_SHMEM_LINE()` evaluates `offset` multiple times only as an expression argument and reads four adjacent words. It is diagnostic-only, but using it on side-effecting offset expressions would be unsafe.
- MMIO access macros do no barriers beyond the semantics of `readl`/`writel`/`writew`, and do not validate offsets. Incorrect constants can directly touch wrong hardware registers.
- Shared-memory and bootcode offsets are protocol contracts with firmware. Incorrect message codes, masks, sequence handling, or timeout values can leave the driver and firmware out of sync during reset, suspend, shutdown, WOL, or diagnostics.

## Unresolved Cross-Chunk References

- Earlier chunks define the hardware descriptor/status/statistics/header structures used directly here: `struct bnx2_tx_bd`, `struct bnx2_rx_bd`, `struct status_block`, `struct status_block_msix`, `struct statistics_block`, and `struct l2_fhdr`.
- Earlier chunks also define many register constants referenced by the implementation paths that consume these structures, including PCI config, EMAC, RPM, RV2P, context, host-coalescing, and NVM registers.
- The `FW_MIPS_FILE_*` and `FW_RV2P_FILE_*` firmware file-name constants are consumed near the firmware structures but are outside this chunk.
- `bnx2_shmem_rd()`, `bnx2_shmem_wr()`, `bnx2_reg_rd_ind()`, and `bnx2_reg_wr_ind()` are implementation helpers in `bnx2.c`, not visible in this header chunk.
- Lines 7358-7368 define `BNX2_BC_STATE_RESET_TYPE_DRV_*` using unprefixed names such as `DRV_MSG_CODE`, `DRV_MSG_CODE_RESET`, `DRV_MSG_CODE_UNLOAD`, `DRV_MSG_CODE_SHUTDOWN`, `DRV_MSG_CODE_WOL`, and `DRV_MSG_CODE_DIAG`. Within the visible Broadcom driver subtree, the defined names are `BNX2_DRV_MSG_CODE*`, and `BNX2_DRV_MSG_CODE_WOL` is not present. These macros appear unused in `bnx2.c`, but if compiled by a new consumer they would require aliases or corrected names.
- Line 7200 spells `#define BNX2_SHARED_HW_CFG POWER_CONSUMED 0x00000038`, which creates a function-like macro-style token sequence rather than a usable `BNX2_SHARED_HW_CFG_POWER_CONSUMED` constant. No in-subtree user was found, so this is likely dormant but should be treated as a source-contract hazard.
