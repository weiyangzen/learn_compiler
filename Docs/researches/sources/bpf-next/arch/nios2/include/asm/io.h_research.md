# Research: sources/bpf-next/arch/nios2/include/asm/io.h

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/include/asm/io.h`
- Purpose/integration: Nios II MMIO API declarations and physical/virtual address conversion helpers.
- Key symbols/deps: `IO_SPACE_LIMIT 0` because PCI is unsupported, `ioremap()`/`iounmap()` prototypes, `phys_to_virt()` via `CONFIG_NIOS2_KERNEL_REGION_BASE`, `virt_to_phys()` by clearing top 3 bits, and inclusion of `asm-generic/io.h`.
- Study notes: the mapping model is simple fixed-offset translation, consistent with boot code and console helpers.
