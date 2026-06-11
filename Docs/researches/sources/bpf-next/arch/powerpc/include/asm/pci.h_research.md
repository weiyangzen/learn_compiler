# Research: sources/bpf-next/arch/powerpc/include/asm/pci.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pci.h`
- Purpose: top-level PowerPC PCI arch header.
- Important symbols/config: probe-mode constants, minimum I/O/MEM windows, legacy IDE IRQ hook, DMA-ops setup, mmap/legacy access declarations, PHB dynamic add/remove APIs, OF scanning, and resource/io-space helpers.
- Dependencies/integration: depends on `ppc_md`, DMA mapping, PCI host-bridge layer, OF PCI discovery, and PPC64-specific bridge setup.
- Risks/study notes: much of the behavior is PPC64-only despite the generic name; code must check config coverage before assuming exported helpers exist.
