# Research: sources/bpf-next/drivers/net/ethernet/via/via-velocity.c

Source group: `group-002672-f05646bebfab`
Grouped report: `Docs/researches/groups/group-002672-f05646bebfab_research.md`

## `sources/bpf-next/drivers/net/ethernet/via/via-velocity.c`
- Purpose: netdev driver for VIA Velocity gigabit controllers, supporting PCI and platform instantiation, multi-queue TX descriptor hardware, checksum/VLAN offload, CAM-based multicast/VLAN filtering, interrupt coalescing, WOL, and PM suspend/resume.
- Important symbols/configuration: large module-param surface via `VELOCITY_PARAM` arrays (`RxDescriptors`, `TxDescriptors`, `rx_thresh`, `DMA_length`, `IP_byte_align`, `flow_control`, `speed_duplex`, `wol_opts`) plus scalar `rx_copybreak`; chip table currently exposes `CHIP_TYPE_VT6110`.
- Core data model: `velocity_info` in the header carries MAC register mapping, option state, RX/TX ring pools, per-queue transmit bookkeeping, MIB counters, VLAN bitmaps, WOL state, PM context, and NAPI. This C file programs those abstractions through `via-velocity.h` register/descriptor helpers.
- Runtime flow: probe allocates a netdev, resolves PCI or OF resources, maps BAR/register space, reads MAC/PHY state, parses per-instance module options, and registers the netdev. `velocity_open` allocates DMA rings lazily, powers the chip to D0, cold-initializes registers, requests IRQ, hands RX descriptors to hardware, and enables NAPI/interrupts. IRQ acks ISR, schedules NAPI, and defers RX/TX service plus error handling. TX maps skb head/frags into one descriptor with up to 7 segments; RX may copy tiny packets or recycle the full DMA skb.
- Dependencies/integration: depends on the companion header for nearly all register definitions/macros and on MII, ethtool, NAPI, CRC helpers, OF/platform, PCI PM, inet notifier support for ARP-based WOL, and DMA APIs.
- Risks: the driver mixes old-style `net_device_stats` with hardware MIB accounting; TX and RX ring management is custom and multi-queue-aware but only queue 0 is used in the visible TX path. WOL/PM logic is elaborate and context-save based, which is a classic area for regressions. Some code still reflects out-of-tree heritage and hardware-specific magic constants.
- Study notes: interrupt moderation is programmable via ethtool coalesce hooks and encoded timer fields; MTU changes are handled by building fresh rings in a temporary `velocity_info` and swapping RX/TX state under locks.
