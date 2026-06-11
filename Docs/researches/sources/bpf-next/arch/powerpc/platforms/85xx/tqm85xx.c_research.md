# Research: sources/bpf-next/arch/powerpc/platforms/85xx/tqm85xx.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/tqm85xx.c`
- Purpose/role: common machine support for several TQ Components TQM85xx boards.
- Key symbols/deps: multi-compatible `board[]`, MPIC + CPM2 PIC init, `tqm85xx_ti1520_fixup()` PCI quirk for TI CardBus controller, CPU info reporting.
- Risks/study notes: PCI fixup is guarded by `machine_is(tqm85xx)` to avoid cross-platform side effects; broad compatible list makes this a family board file.
