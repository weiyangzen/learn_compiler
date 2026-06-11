# Research: sources/bpf-next/drivers/misc/altera-stapl/Makefile

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/altera-stapl/Makefile`
Purpose: link composition for the STAPL driver.
Important symbols: `altera-stapl-y = altera-jtag.o altera-comp.o altera.o`; `altera-lpt.o` is included only when `CONFIG_HAS_IOPORT`.
Dependencies: Kbuild object aggregation.
Integration role: shows the subsystem split: decompression, JTAG state machine, interpreter, and optional LPT backend.
Risks: none in logic; it highlights that LPT fallback is optional, not mandatory.
Study notes: the top-level module name is `altera-stapl.o`, not one object per interface.
