# Research: sources/bpf-next/drivers/i3c/master/Makefile

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/master/Makefile`
- Purpose: build map for I3C master-controller backends.
- Important symbols/config: one object per controller family, plus `mipi-i3c-hci/` as a subdirectory.
- Dependencies: each object is gated by its matching Kconfig symbol.
- Integration role: ties hardware-specific controllers into the I3C core build.
- Risks: none in runtime logic.
- Study notes: `ast2600-i3c-master.o` is layered on top of `dw-i3c-master.o`, matching the Kconfig dependency.
