# Research: sources/bpf-next/drivers/gpio/gpio-ts5500.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ts5500.c`
- Purpose: legacy Technologic Systems TS-5500/TS-5600 DIO block driver using raw I/O ports and static per-block pin maps.
- Important symbols/config: `struct ts5500_dio` tables describe value/control ports, direction capability, and optional hardwired IRQ for each line; supported blocks are DIO1, DIO2, and LCD-as-DIO.
- Dependencies/integration: platform ID chooses the pin table, raw `inb()/outb()` access, platform IRQ resource used only for the one IRQ-capable input per block.
- Risks/study notes: shared port `0x7d` is tracked through global `hex7d_reserved`, so multi-instance behavior depends on probe order; IRQ support is intentionally narrow and hardware-specific.
