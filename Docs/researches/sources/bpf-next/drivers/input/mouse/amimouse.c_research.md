# Research: sources/bpf-next/drivers/input/mouse/amimouse.c

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/amimouse.c`
- Purpose: Minimal Amiga platform mouse driver using vertical blank IRQs and Amiga custom chip registers.
- Important symbols/configuration: Global last-position state `amimouse_lastx/lasty`; `amimouse_interrupt()` reads `amiga_custom.joy0dat` and `potgor`, computes wrapped deltas, and reports `REL_X/REL_Y` plus three buttons; `amimouse_open()/close()` manage `IRQ_AMIGA_VERTB`.
- Dependencies: Platform-only code via `<asm/amigahw.h>`, `<asm/amigaints.h>`, `ciaa`, and `amiga_custom`; input core and platform driver registration.
- Integration role: Registers a single `input_dev` through `module_platform_driver_probe()`, with no custom PM or reconnect logic; this is a hardware-specific leaf driver.
- Risks/study notes: Motion decoding depends on 8-bit wraparound math and periodic IRQ sampling, so missed interrupts or hardware timing issues can manifest as jumps. Button polarity is hardware-derived and not abstracted.
