# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/flipper-pic.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/flipper-pic.c`
Purpose: interrupt-controller driver for Nintendo Flipper PIC on GameCube/Wii.

Important symbols/configuration: 32 IRQ lines, register offsets `FLIPPER_ICR/IMR/RESET`, `irq_chip` ops for level-triggered handling, `irq_domain` creation, `flipper_pic_get_irq()`, and utility hooks `flipper_quiesce()`, `flipper_platform_reset()`, `flipper_is_reset_button_pressed()`.

Dependencies: OF parent compatibility `"nintendo,flipper-pi"`, MMIO helpers, generic irqdomain APIs.

Integration role: machine IRQ backend for GameCube and one of two controllers on Wii.

Risks: `BUG_ON` in probe path makes DT mismatches fatal. No `iounmap` on success by design, so controller stays permanently mapped. Reset button semantics depend on `FLIPPER_ICR_RSS` polarity.

Study notes: the controller is simple: pending = `ICR & IMR`, mapped as `IRQ_LEVEL`. Compare with `hlwd-pic.c` for Wii’s second controller.
