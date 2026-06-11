# Research: sources/bpf-next/arch/loongarch/include/asm/addrspace.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/addrspace.h`
Purpose: LoongArch virtual/physical address-space constants and mappings. Key items: defines `PHYS_OFFSET`, DMW bases for IO/cache/uncache/writecombine, physical mask width by word size, `TO_PHYS/TO_CACHE/TO_UNCACHE`, `PAGE_OFFSET`, fixed-address top, 32/64-bit range bases, `PHYSADDR`, PCI IO window layout, and `PHYS_LINK_KADDR`. Dependencies/integration: foundational for MM, ioremap, kernel load address, and port IO mapping. Risks/study: many macros are config-word-size dependent; DMW and write-combine bases are part of the hardware memory model.
