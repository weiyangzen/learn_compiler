# Research: sources/bpf-next/drivers/net/ethernet/seeq/ether3.c

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/seeq/ether3.c`
Purpose: legacy Acorn/ANT Ether3 driver for SEEQ nq8005-based cards, implementing expansion-card probe, buffer-memory self-test, interrupt-driven TX/RX, watchdog recovery, and multicast/promiscuous mode.

- Important symbols/config: bus-width probing (`ether3_probe_bus_8/16`), shared buffer helpers (`ether3_setbuffer`, `ether3_{read,write}buffer`), ring layout constants from `ether3.h`, and `ether3_netdev_ops`.
- Dependencies: Acorn expansion-card APIs (`ecard_*`), raw MMIO helpers/macros from `ether3.h`, skbuff/netdev core, and a timer for LED activity.
- Integration role: standalone netdev driver for a specific legacy bus/card family. It manages on-card SRAM directly instead of descriptor rings and uses a classic interrupt path without NAPI.
- Visible risks: `ether3_probe()` ignores the return value of `ether3_addr()` and still programs `dev_addr`, so a bad ROM read can propagate garbage; receive path does unaligned type-punning loads/stores on packet data and MAC addresses, which is brittle on stricter architectures; `ether3_setmulticastlist()` clears only `CFG1_RECVPROMISC` before ORing a new mode, so old receive-mode bits can persist.
- Study notes: TX uses 16 fixed 0x600-byte slots in card RAM, RX occupies the upper buffer range, and the driver intentionally receives CRC to work around chip behavior that can drop the last two bytes of a frame.
