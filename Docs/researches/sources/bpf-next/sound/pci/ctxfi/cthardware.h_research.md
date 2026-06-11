# Research: sources/bpf-next/sound/pci/ctxfi/cthardware.h

Source group: `group-004242-3e0779cc71dc`
Grouped report: `Docs/researches/groups/group-004242-3e0779cc71dc_research.md`

## `sources/bpf-next/sound/pci/ctxfi/cthardware.h`
Purpose: central hardware abstraction for ctxfi. Important symbols: enums for chip/model/ADC source, `struct capabilities`, and especially `struct hw`, a large vtable covering card init/PLL/power, SRC/SRCIMP/AMIXER/DAIO control-block allocation and programming, timer/IRQ hooks, and PCI/MMIO state. Integration role: every higher-level ctxfi subsystem programs hardware indirectly through this interface, letting 20k1 and 20k2 backends share the same resource/topology code. Risks/study notes: the interface surface is wide, so backend completeness and semantic alignment are critical; many call sites rely on method groups behaving transactionally with separate `commit_write()` phases.
