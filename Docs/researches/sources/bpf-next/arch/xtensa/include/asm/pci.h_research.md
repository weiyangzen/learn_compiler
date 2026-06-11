# Research: sources/bpf-next/arch/xtensa/include/asm/pci.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/pci.h`
Purpose: Xtensa PCI policy header.
Key pieces: bus assignment default, minimum IO/MEM windows, `HAVE_PCI_MMAP`, and includes for DMA/IO assumptions.
Integration/risk/study: states that PCI address space equals physical memory space for bounce-buffer decisions.
