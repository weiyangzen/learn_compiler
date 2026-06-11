# Research: sources/bpf-next/drivers/parisc/eisa.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/eisa.c`
- Purpose: EISA bus support for PA-RISC Mongoose/Wax adapters, covering port I/O translation, 8259-style PIC interrupt handling, EEPROM discovery, and root-bus registration.
- Important symbols/config: `eisa_permute()` maps EISA port numbers into PA-RISC MMIO space; `eisa_in*/out*()` expose EISA accesses; `eisa_interrupt_type`, `eisa_irq()`, and `init_eisa_pic()` implement interrupt masking/unmasking and PIC programming; `eisa_probe()` claims IO/MMIO resources, installs IRQ handlers, maps EEPROM, enumerates the bus, and registers the root.
- Dependencies: EISA core, EEPROM/enumerator helpers, CCIO resource hooks, `request_irq`, PIC programming through port I/O, boot-time `__setup("eisa_irq_edge="...)`.
- Integration role: this file is the runtime bus controller for EISA devices, while `eisa_enumerator.c` interprets EEPROM contents and `eisa_eeprom.c` exposes raw EEPROM data.
- Risks: single-global `eisa_dev` assumes one adapter; IRQ trigger configuration is partly command-line driven instead of fully EEPROM-driven; resource naming/flags show at least one likely typo (`io_space` setup writes `lmmio_space.flags = IORESOURCE_IO`).
- Study notes: follow probe order carefully: claim bus resources, install interrupt model, discover EEPROM base, enumerate slots, then register as an EISA root.
