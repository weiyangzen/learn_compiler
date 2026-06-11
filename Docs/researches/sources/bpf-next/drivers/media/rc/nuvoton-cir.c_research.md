# Research: sources/bpf-next/drivers/media/rc/nuvoton-cir.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/nuvoton-cir.c`
Purpose: PnP driver for Nuvoton/Winbond CIR hardware, managing both active receive/transmit logic and a separate wake-capable CIR block with programmable wake sample FIFO. Important symbols are extensive register helpers, hardware detection/EFM access, `nvt_enable_cir()/nvt_disable_cir()`, wake FIFO programming via `nvt_ir_raw_set_wakeup_filter()` and sysfs `wakeup_data`, IRQ handling for RX FIFO events, and logical-device init for CIR plus CIR_WAKE. Dependencies are PnP, port I/O, rc-core raw decoding/encoding, sysfs attributes, and chip-specific constants from `nuvoton-cir.h`. Risks/study notes: this is a stateful Super-I/O driver with shared IRQ and wake logic; correct EFM sequencing, FIFO clears, and suspend/remove wake re-enable behavior are the main integration-sensitive parts.
