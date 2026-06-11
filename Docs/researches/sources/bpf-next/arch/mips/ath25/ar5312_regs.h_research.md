# Research: sources/bpf-next/arch/mips/ath25/ar5312_regs.h

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/ath25/ar5312_regs.h`
Purpose: register and bitfield definitions for AR5312/AR2312/AR2313 hardware blocks.

Important symbols/configuration: CPU/misc IRQ numbering, address map for WLAN/ENET/SDRAM/flash/GPIO/reset, reset/timer/clock/watchdog fields, flash-controller geometry/width fields, and SDRAM address-check fields used for RAM sizing.

Dependencies: backend-only hardware contract header.

Integration role: feeds both `ar5312.c` and `early_printk.c`.

Risks: duplicated `AR5312_CLOCKCTL1_*` definitions appear twice for AR5312/AR2312, which is benign but noisy; comments note unsupported 32-bit flash width and other hardware caveats.

Study notes: pairing this with `ar5312_cpu_frequency()` and `ar5312_flash_init()` makes the bitfield usage easy to verify.
