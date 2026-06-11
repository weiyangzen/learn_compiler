# Research: sources/bpf-next/arch/mips/ralink/bootrom.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/ralink/bootrom.c`
Purpose: expose boot ROM contents through debugfs. Key symbols: fixed `membase` at `KSEG1ADDR(BOOTROM_OFFSET)`, `bootrom_show()`, and `bootrom_setup()`. Dependencies: debugfs and seq_file. Integration role: optional debug-only inspection tool created at `postcore_initcall`. Risks/study notes: raw `seq_write()` of a physical ROM window assumes direct readable mapping and exposes 32 KiB of ROM verbatim to root.
