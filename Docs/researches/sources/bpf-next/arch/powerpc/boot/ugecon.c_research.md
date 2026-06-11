# Research: sources/bpf-next/arch/powerpc/boot/ugecon.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/ugecon.c`
Purpose: USB Gecko early-console support for GameCube/Wii. Key symbols: EXI register offsets, `ug_io_transaction()`, `ug_putc()`, `ug_console_write()`, `ug_probe()`, `ug_grab_exi_io_base()`. Dependencies: DT compatible lookup for `"nintendo,flipper-exi"`, MMIO, barrier, console hooks. Role: probes EXI slots for a USB Gecko adapter and, if found, provides a polled debug output path. Risks/study: only output is implemented; probing and transfers rely on strict EXI register semantics and slot offsets.
