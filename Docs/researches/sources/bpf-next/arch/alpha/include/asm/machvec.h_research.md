# Research: sources/bpf-next/arch/alpha/include/asm/machvec.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/machvec.h`
Purpose: runtime machine vector describing chipset- and platform-specific behavior. Key symbols: `struct alpha_machine_vector`, `alpha_mv`, fields for I/O ops, IRQ hooks, PCI hooks, HAE state, system-specific union. Depends on many forward declarations and is consumed heavily by `asm/io.h`, DMA, PCI, and init code. Risks/study: early fields are layout-sensitive for assembly (`entry.S` comment), so reordering would be unsafe.
