# Research: sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_net.h

Source group: `group-002671-6a699aae842a`
Grouped report: `Docs/researches/groups/group-002671-6a699aae842a_research.md`

## `sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_net.h`
- Purpose: shared hardware/software contract for the PS3 Gelic Ethernet and wireless drivers.
- Important symbols/configuration: descriptor counts (`GELIC_NET_{RX,TX}_DESCRIPTORS`), MTU/frame limits, interrupt mask bits, DMA status enums, LV1 control codes, VLAN/PHY indices, and the packed hardware descriptor layout `struct gelic_hw_regs`.
- Core data structures: `struct gelic_descr` wraps one packed HW descriptor plus Linux links/SKB state; `struct gelic_descr_chain` tracks head/tail; `struct gelic_card` owns NAPI, IRQ state, VLAN state, TX/RX rings, timeout work, and the flexible-array descriptor storage.
- Dependencies: Linux net/DMA types, PS3 system bus device types, and inline helpers tying `net_device` private data to `gelic_card`/`gelic_port`.
- Integration role: this header is effectively the ABI between `ps3_gelic_net.c` and `ps3_gelic_wireless.c`; wireless reuses the same card, IRQ mask, descriptor engine, and common netdev helpers.
- Risks/study notes: many status fields are explicitly big-endian and packed, so endianness conversions are part of the ABI; the flexible-array `descr[]` plus alignment assumptions are enforced with `BUILD_BUG_ON`, which is central to the DMA layout.
