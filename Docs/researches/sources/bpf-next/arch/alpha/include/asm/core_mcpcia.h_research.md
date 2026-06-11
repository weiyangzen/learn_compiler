# Research: sources/bpf-next/arch/alpha/include/asm/core_mcpcia.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/core_mcpcia.h`
Purpose: RAWHIDE/MCPCIA sparse-space PCI core logic definitions plus inline accessors. Key symbols: `MCPCIA_*` space/CSR macros, `MCPCIA_ONE_HAE_WINDOW`, `MCPCIA_FROB_MMIO`, `__mcpcia_is_mmio()`, `mcpcia_ioread*`/`iowrite*`. Depends on `asm/mce.h`, `asm/io.h`-level `set_hae()`, and `asm/io_trivial.h`; role is translating Alpha virtual addresses to MCPCIA sparse/dense bus cycles. Risks/study: HAE-window configuration changes semantics, 8/16-bit ops are sparse-only and endian/shift sensitive, and the MMIO test (`addr & 0x80000000UL`) is a chipset convention.
