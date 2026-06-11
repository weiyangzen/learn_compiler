# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/hlwd-pic.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/hlwd-pic.c`
Purpose: interrupt-controller driver for Wii’s Hollywood PIC, including cascade mode from a parent interrupt.

Important symbols/configuration: Broadway/Starlet cause/mask registers, chained handler `hlwd_pic_irq_cascade()`, domain mapping, `hlwd_pic_get_irq()`, `hlwd_pic_probe()`, and `hlwd_quiesce()`.

Dependencies: OF discovery of `"nintendo,hollywood-pic"` nodes, IRQ parsing for cascaded instances, MMIO helpers.

Integration role: supplements Flipper PIC on Wii; handles Hollywood-originated interrupts and ensures Broadway owns unmasked lines by clearing Starlet masks.

Risks: `hlwd_pic_probe()` only retains the first compatible node with `interrupts` property; other instances are ignored. Chained handler logs spurious interrupts but otherwise assumes a strict level-trigger protocol.

Study notes: distinguish two modes: direct polling via `hlwd_pic_get_irq()` and cascaded dispatch via `hlwd_pic_irq_cascade()` when attached behind another controller.
