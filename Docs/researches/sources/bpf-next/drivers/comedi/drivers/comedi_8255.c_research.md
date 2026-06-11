# Research: sources/bpf-next/drivers/comedi/drivers/comedi_8255.c

Source group: `group-001203-fc8c8c9a8d5e`
Grouped report: `Docs/researches/groups/group-001203-fc8c8c9a8d5e_research.md`

## `sources/bpf-next/drivers/comedi/drivers/comedi_8255.c`
- Purpose: generic 8255 PPI digital I/O support, exposing an 8255 as a single 24-channel Comedi DIO subdevice.
- Important symbols/configuration: `subdev_8255_private` stores an opaque `context` plus an `io` callback. Initialization helpers are `subdev_8255_io_init()`, `subdev_8255_mm_init()`, and `subdev_8255_cb_init()`. Direction is configured in four hardware blocks via `subdev_8255_insn_config()`.
- Dependencies: Comedi core and `comedi_8255.h`; optional port-I/O support under `CONFIG_HAS_IOPORT`.
- Integration role: foundational helper consumed by many device drivers in this manifest. It centralizes bitfield reads/writes, port grouping semantics, and control word generation.
- Risks: only mode 0 semantics are modeled. Direction is block-granular, so per-channel requests are rounded to the relevant 8-bit or 4-bit group. The callback API pushes all bus/register correctness to the parent driver.
- Study notes: `subdev_8255_do_config()` is the key translation from Comedi `io_bits` to 8255 control word. This file is small but important because many drivers rely on it instead of duplicating DIO logic.
