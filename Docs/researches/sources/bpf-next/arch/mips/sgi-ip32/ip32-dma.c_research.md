# Research: sources/bpf-next/arch/mips/sgi-ip32/ip32-dma.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip32/ip32-dma.c`
- Purpose: platform DMA-address translation for the IP32 CRIME memory map.
- Key symbols: `phys_to_dma()`, `dma_to_phys()`, `RAM_OFFSET_MASK`.
- Dependencies/integration: implements the documented split where CPU, PCI, and non-PCI devices see different aliases of the same RAM.
- Risks/study notes: the code treats `dev == NULL` as “non-PCI device,” which is a subtle ABI contract callers must honor.
