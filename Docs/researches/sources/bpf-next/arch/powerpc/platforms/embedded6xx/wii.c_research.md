# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/wii.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/wii.c`
Purpose: Wii machine definition, hardware register mapping, reset/poweroff GPIO control, and dual interrupt-controller setup.

Important symbols/configuration: Hollywood control/GPIO MMIO offsets, `wii_ioremap_hw_regs()`, `wii_setup_arch()`, restart and power-off sequences, combined `wii_pic_probe()` calling both Flipper and Hollywood PIC probes, and OF population for `"nintendo,hollywood"`.

Dependencies: Flipper PIC, Hollywood PIC, USB Gecko udbg, OF resource mapping, `pm_power_off`.

Integration role: top-level Wii board glue between controller drivers and platform lifecycle hooks.

Risks: reset/poweroff are hard-coded register pokes with no fallback. `get_irq` stays `flipper_pic_get_irq`, so Hollywood interrupts rely on cascade routing rather than direct machine polling. Mapped control/GPIO pointers are never unmapped.

Study notes: power-off path explicitly transfers shutdown GPIO ownership to ARM/Starlet-facing registers before asserting it, which is a key platform detail.
