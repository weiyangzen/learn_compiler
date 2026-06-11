# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/rtl8xxxu.h

Source group: `group-002858-7d9cb47c08cc`
Grouped report: `Docs/researches/groups/group-002858-7d9cb47c08cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/rtl8xxxu.h`
- Purpose: central ABI/header for the `rtl8xxxu` driver family. It defines chip IDs, RX/TX descriptor layouts, firmware headers, EFUSE layouts, per-device state, and the chip-ops vtable.
- Important symbols: `enum rtl8xxxu_rtl_chip`, `rtl8xxxu_rxdesc16/24`, `rtl8xxxu_txdesc32/40`, H2C/C2H enums and payload unions, `rtl8xxxu_priv`, `rtl8xxxu_fileops`, and the many EFUSE structs for different chips.
- Dependencies: directly includes Linux USB/mac80211 headers and uses kernel types, rate info, LED classdev, URBs, delayed work, bitmaps, and EWMA helpers.
- Integration role: all runtime code hangs off `struct rtl8xxxu_priv` plus `struct rtl8xxxu_fileops`; generic code calls per-chip callbacks for power-on, PHY init, channel config, RX parsing, TX descriptor fill, firmware messaging, and TX power programming.
- Hardware/ABI relevance: descriptor structs and EFUSE structs are layout-sensitive, often `__packed`, little-endian aware, and use bitfields; they encode the wire format exchanged with device DMA and firmware.
- Risks: bitfield structs are fragile across endianness/compiler assumptions, many unions overlay raw bytes with typed layouts, and per-chip EFUSE offsets are easy to misread because fields move between variants.
- Study notes: start with `rtl8xxxu_priv` and `rtl8xxxu_fileops` to understand control flow, then read RX/TX descriptors, then EFUSE structs, then the helper prototypes split into generic, gen1, and gen2 paths.
