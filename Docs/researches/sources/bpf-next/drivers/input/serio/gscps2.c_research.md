# Research: sources/bpf-next/drivers/input/serio/gscps2.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/serio/gscps2.c`
- Purpose: serio host driver for HP GSC PS/2 ports on PA-RISC workstations.
- Important symbols: `struct gscps2port`, shared global `ps2port_list`, low-level helpers `gscps2_flush()`, `gscps2_writeb_output()`, `gscps2_enable()`, shared interrupt routine `gscps2_interrupt()`.
- Dependencies: PA-RISC device/IRQ APIs, MMIO access, serio core, spinlocks.
- Integration role: handles quirky shared-interrupt keyboard/mouse PS/2 ports by quickly buffering bytes from all ports before reporting them to upper layers.
- Risks: manual buffer management and global port list make concurrency subtle; some memory-region handling is compiled out with `#if 0`; probe/remove paths use old-style raw allocation and manual cleanup.
- Study notes: the two-phase IRQ strategy is the key insight here: first drain hardware from all ports under lock, then report buffered bytes afterward to minimize shared-port interference.
