# Research: sources/bpf-next/arch/mips/pci/pci-malta.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-malta.c`
Purpose: board-specific PCI host bridge selection/init for MIPS Malta and related evaluation boards. Key symbols: three controller/resource sets (`bonito64`, `gt64120`, `msc`), and `mips_pcibios_init()` which reads host-controller registers to derive apertures and offsets. Dependencies: chipset-specific register macros from GT64120, Bonito64, MSC01, and optional IOCU coherence programming. Integration role: computes runtime resource windows, updates global I/O/memory limits, then registers exactly one controller. Risks/study notes: multiple paths contain `BUG_ON` for unsupported remap masks; resource sizing is derived from live hardware register state, not static DT data.
