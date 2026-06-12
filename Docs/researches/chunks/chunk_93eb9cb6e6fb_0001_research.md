# Chunk Research: chunk_93eb9cb6e6fb_0001

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnx2.h`
Line range: 1-5628

## Scope

This chunk is the first 5,628 lines of the Broadcom/QLogic `bnx2` Ethernet driver header. It is not executable C logic; it is the hardware ABI layer for the driver. It defines DMA descriptor layouts, status/statistics structures shared with hardware/firmware, L2 context offsets, and a large register/bitfield namespace generated from RTL. The implementation that consumes this API is expected to live in later source files such as the `bnx2` C driver and possibly later chunks of this header.

## APIs And Exports

The visible API surface is a set of C structs and preprocessor constants:

- Header guard: `BNX2_H`.
- DMA descriptor structs:
  - `struct bnx2_tx_bd` exposes transmit buffer descriptor fields: high/low DMA address, MSS/byte count, VLAN tag, and flag bits for checksum offload, VLAN tagging, coalescing, CRC suppression, start/end markers, software option flags, SNAP, and LSO.
  - `struct bnx2_rx_bd` exposes receive buffer descriptor fields: high/low DMA address, buffer length, and flags for nopush, dummy, start, and end.
  - `BNX2_RX_ALIGN` sets receive buffer alignment to 16 bytes.
- Status block structs:
  - `struct status_block` exposes attention bits, acknowledged attention bits, TX quick consumer indexes, RX quick consumer indexes, completion producer index, command consumer index, status index, block number, and padding/unused fields.
  - `struct status_block_msix` is the compact MSI-X status-block variant with one TX quick consumer index, one RX quick consumer index, completion/command indexes, status index, and block number.
  - `BNX2_SBLK_MSIX_ALIGN_SIZE` sets MSI-X status block alignment to 128 bytes.
- `struct statistics_block` exports host-readable counters for octets, bad octets, unicast/multicast/broadcast packets, MAC errors, collision classes, packet-size buckets, flow-control frames/events, receive filter/rule/FTQ/MBUF drops, generic firmware stats, and `FwRxDrop`.
- `struct l2_fhdr` exports the L2 receive frame header with status/error flags, RSS hash, packet length, VLAN tag, and IP/TCP/UDP checksum fields. `BNX2_RX_OFFSET` derives the receive payload offset as `sizeof(struct l2_fhdr) + 2`.
- L2 context and L2 BD-chain context macros define register/context offsets and encoded status-block ids:
  - `BNX2_L2CTX_*` covers L2 context type, command type, TX host indexes/sequences, hardware BD addresses, and XI variant offsets.
  - `BNX2_L2CTX_L5_STATUSB_NUM(sb_id)` and `BNX2_L2CTX_L2_STATUSB_NUM(sb_id)` encode nonzero status block ids by adding 7 and shifting into L5/L2 status block fields.
- Register groups exported in this chunk include:
  - PCI config/GRC windows/MSI/MSI-X/PCIe capability registers: `BNX2_PCICFG_*`, `BNX2_PCI_*`, `BNX2_MSIX_*`.
  - Misc/reset/clock/SPIO/SMBus/parity/BIST/OTP/PLL/general hardware control registers: `BNX2_MISC_*`.
  - NVM/flash/EEPROM register interface: `BNX2_NVM_*`.
  - DMA engine configuration, arbitration, tag RAM, channel status, and fuse registers: `BNX2_DMA_*`.
  - Context memory/cache/lock/CAM registers: `BNX2_CTX_*`.
  - Ethernet MAC mode/status/filter/statistics/debug/MDIO registers: `BNX2_EMAC_*`.
  - Receive processor/rule checker/ACPI pattern/RPM debug registers: `BNX2_RPM_*`.
  - RSS lookup registers: `BNX2_RLUP_*`.
  - Receive buffer pool registers and MTU-derived watermarks: `BNX2_RBUF_*`.
  - RV2P processor and queue registers: `BNX2_RV2P_*`.
  - Message queue mapping and memory access registers: `BNX2_MQ_*`.
  - TX scheduler, TX BD reader/cache, TX DMA, and host-coalescing registers: `BNX2_TSCH_*`, `BNX2_TBDR_*`, `BNX2_TBDC_*`, `BNX2_TDMA_*`, `BNX2_HC_*`.

The macros are designed as direct inputs to memory-mapped IO operations. They encode absolute register offsets, masks, shifts, enumerated values, and precomputed default values such as `BNX2_MQ_MAP_L2_3_DEFAULT`.

## Control Flow Encoded By The Chunk

There are no functions or callable control-flow constructs in this range. Operational flow is implicit in command/status bit definitions:

- Device setup and reset flow is represented by `BNX2_PCICFG_MISC_CONFIG_*`, `BNX2_MISC_COMMAND_*`, and `BNX2_MISC_ENABLE_{STATUS,SET,CLR}_BITS_*`, which gate global blocks such as TX scheduler, TX/RX DMA, EMAC, host coalescing, context, mailbox, management processor, timer, and RV2P units.
- Interrupt acknowledgement and masking are represented by `BNX2_PCICFG_INT_ACK_CMD_*`, status blocks, MSI/MSI-X table/PBA offsets, `BNX2_HC_COMMAND_*`, `BNX2_HC_CONFIG_*`, `BNX2_HC_COALESCE_NOW_*`, and per-status-block coalescing/timer registers.
- NVM access flow is represented by `BNX2_NVM_COMMAND_*`, status FSM values, write/read/address registers, arbitration request/grant bits, access-enable bits, write-enable/write-disable commands, flash-size/vendor fields, and reconfiguration completion.
- DMA flow is represented by `BNX2_DMA_COMMAND_ENABLE`, DMA byte/word swap configuration, maximum payload/read request size controls, read/write master settings, arbitration mode/timers, tag RAM validity, and channel status registers.
- Context-cache flow is represented by context lock request/grant/status bits, lock types/modes, context read/write request bits, page-table setup, cache flush/status, CAM reset/invalidate/search/read/write, and error/status registers.
- MAC/link/MDIO flow is represented by EMAC reset, port mode, forced link, SerDes mode, link status/change/autoneg bits, attention-enable bits, MDIO command/status/mode fields, and RX/TX MAC debug states.
- Receive classification flow is represented by RPM sort-user enable fields, VLAN filters, IPv6 programmable extension fields, repeated rule-checker control/value-mask pairs, default rule classing, and ACPI pattern programming.
- Receive-buffer flow is represented by RBUF free/init/alloc/free/select requests and formulas for XOFF/XON/drop/keep thresholds from MTU.
- TX path flow is represented by TX BD reader command/status/config bits, TX BD cache CAM opcodes, and TX DMA command/status/config/producer/consumer/error registers.
- Host-coalescing flow is represented by base status/statistics DMA addresses, quick-consumer/completion trips, per-class tick timers, periodic/statistic collection ticks, statistic selector multiplexers, MSI state visibility, forced interrupt bits, and per-status-block repeated configuration blocks.

## State And Data Model

The chunk exposes several kinds of state:

- Host memory state shared with hardware:
  - TX and RX BDs are DMA-visible descriptors.
  - Status blocks are DMA-written by hardware/firmware and read by the driver to find consumer/producer progress.
  - `statistics_block` is a hardware/firmware statistics snapshot target.
  - `l2_fhdr` is prepended/associated with received packets and carries parse status, errors, RSS hash, packet length, VLAN tag, and checksums.
- Hardware block state:
  - Enable/disable, abort, reset, parity, clock, power, and attention state for major internal engines.
  - PCI/PCI-X/PCIe config state, BAR/expansion ROM sizing, MSI/MSI-X addresses/masks/PBA, and GRC window state.
  - NVM/OTP/FUSE state for flash/EEPROM and one-time programmable data.
  - DMA state, including endian conversion, transaction sizing, arbitration, channel status, and tag RAM tracking.
  - Context cache and CAM state for connection/context memory.
  - EMAC state for link, MAC filtering, flow control, MDIO, RX/TX statistics, and debug FSMs.
  - RPM/RLUP/RBUF/RV2P/MQ/TBDR/TBDC/TDMA/HC states for receive parsing, RSS, receive buffers, firmware processors, queues, TX descriptor handling, TX DMA, and interrupt/statistics coalescing.
- Compile-time layout state:
  - `__BIG_ENDIAN` and `__LITTLE_ENDIAN` change field ordering inside `status_block`, `status_block_msix`, and `l2_fhdr`.
  - TE/XI-suffixed macro variants encode hardware-generation differences with overlapping bit positions and meanings.

Several macros compute values from runtime inputs:

- `BNX2_L2CTX_L5_STATUSB_NUM(sb_id)` and `BNX2_L2CTX_L2_STATUSB_NUM(sb_id)` encode status-block ids only when the id is greater than zero.
- `BNX2_RBUF_CONFIG_*_VAL(mtu)`, `BNX2_RBUF_CONFIG2_*_VAL(mtu)`, and `BNX2_RBUF_CONFIG3_*_VAL(mtu)` derive receive buffer watermarks from MTU.
- `BNX2_HC_SB_CONFIG_SIZE` and the visible `BNX2_HC_*_OFF` macros derive offsets into repeated HC status-block configuration regions.

## Dependencies And Integration Points

This header depends on Linux kernel integer typedefs such as `u8`, `u16`, and `u32`, and on compiler/architecture endian defines. The header itself does not include those typedefs in this chunk, so includers must arrange the normal kernel include context.

The constants are intended to be consumed by driver code that performs MMIO reads/writes, DMA mapping, ring setup, interrupt acknowledgement, status polling, NVM operations, MDIO transactions, link configuration, statistics collection, and firmware/microcontroller setup. The actual access helpers are not visible in this chunk; they likely appear later in this header or in the corresponding C implementation.

Firmware and hardware dependencies are strong:

- The opening comment says hardware data structures and register definitions are generated from RTL and should not be modified manually.
- Many fields have TE and XI variants, indicating that consumer code must branch on chip family/revision before selecting bit encodings.
- Structures are part of the hardware ABI, so field order and size must match firmware/hardware expectations exactly.

## Risks And Edge Cases

- Endianness-sensitive structs are a major correctness risk. `status_block`, `status_block_msix`, and `l2_fhdr` use different field orderings under `__BIG_ENDIAN` and `__LITTLE_ENDIAN`; missing or incorrect endian defines would make the structs incomplete or incorrectly laid out.
- Several macros use `1L`, `0xffffffffL`, and `1UL` mixed with 32-bit register values. Kernel build targets generally tolerate this, but careless arithmetic or sign extension in consuming code could matter if values are cast or compared unexpectedly.
- TE/XI macro variants often share names with only suffix differences and sometimes overlap bit positions with different meanings. Incorrect chip-family selection can enable the wrong hardware behavior.
- Repeated generated definitions create high typo risk in consumers. Examples include many numbered `BNX2_RPM_RC_CNTL_*`, `BNX2_HC_SB_CONFIG_*`, and statistic selector macros.
- MTU-derived RBUF formulas assume a meaningful MTU around or above 1500. Passing unusually small MTUs could underflow the arithmetic before masking into hardware fields.
- Register definitions include reset, power, NVM write, OTP, fuse, parity, and debug controls. Any consumer bug can cause device reset, persistent configuration damage, or hard-to-debug hardware state.
- The chunk contains generated hardware constants, not validation logic. Bounds checking for status block id, MTU, ring indexes, DMA addresses, and register operation ordering must be in consumer code.

## Unresolved Cross-Chunk References

- The header continues beyond line 5628. This chunk ends inside the host-coalescing (`BNX2_HC_*`) derived-offset block at `BNX2_HC_TX_TICKS_OFF`; the next lines define additional HC offsets (`BNX2_HC_RX_QUICK_CONS_TRIP_OFF`, `BNX2_HC_RX_TICKS_OFF`) and then start `txp_reg`.
- Access helpers such as MMIO read/write macros, driver private structs, chip identification helpers, firmware file structs, shared-memory mailbox definitions, and PHY/link flags are not in this chunk according to the later file outline and must be covered by subsequent chunks.
- Consumers of `struct bnx2_tx_bd`, `struct bnx2_rx_bd`, status blocks, statistics blocks, and `l2_fhdr` are not visible here. Ring management, interrupt handling, receive processing, checksum/RSS interpretation, and stats accumulation need cross-reference to the C implementation.
- The meaning of TE versus XI variants and when each applies is only encoded by suffix in this chunk. Chip-revision selection logic is expected later.
- The complete HC repeated status-block API is split across the chunk boundary. Any merged report should reconcile the partial offset macros here with the continuation immediately after line 5628.

