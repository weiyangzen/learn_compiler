# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_mac.h

Source group: `group-000783-9906947efe4a`
Grouped report: `Docs/researches/groups/group-000783-9906947efe4a_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_mac.h`
- Purpose: Ethernet MAC register-field catalog for configuration, enable/status/interrupts, RMON-adjacent control, address filters, MDIO, and DMA-channel packing.
- Important symbols: `M_MAC_*` config bits, speed/bypass/flow-control enums, packed channel status helpers (`M_MAC_STATUS_*`), frame/VLAN/filter fields, and MDIO pin-control bits.
- Dependencies: relies on `sb1250_defs.h`; many features are pass-gated, with BCM1480 enabling extras like timestamping and split-channel related fields.
- Integration role: used with `sb1250_regs.h` MAC register offsets and `sb1250_dma.h` descriptor semantics to configure SiByte Ethernet ports.
- Risks/study notes: one 64-bit status register packs RX0/RX1/TX0/TX1 substatus at fixed shifts, so interrupt code must shift/mask per channel correctly; several fields change definition across chip passes.
