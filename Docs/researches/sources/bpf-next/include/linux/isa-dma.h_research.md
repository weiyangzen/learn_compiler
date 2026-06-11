# Research: sources/bpf-next/include/linux/isa-dma.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/isa-dma.h`
Purpose: tiny ISA DMA compatibility header exposing whether the PCI ISA DMA bridge is buggy on x86-32 PCI systems. Important symbols/config: external `isa_dma_bridge_buggy` only on `CONFIG_PCI && CONFIG_X86_32`, otherwise compile-time zero macro. Dependencies: arch DMA header. Risks/study notes: callers must tolerate it being either a variable or constant macro.
