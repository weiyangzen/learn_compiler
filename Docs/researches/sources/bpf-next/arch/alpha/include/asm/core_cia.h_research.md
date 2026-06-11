# Research: sources/bpf-next/arch/alpha/include/asm/core_cia.h

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/include/asm/core_cia.h`
- Purpose: Alpha CIA/PYXIS/ALCOR chipset register map plus I/O accessors for sparse/dense PCI spaces.
- Important symbols/config: extensive CSR/memory-space defines, error/status bitfields, `el_CIA_sysdata_mcheck`, inline accessors `cia_ioread*`/`cia_iowrite*`, `cia_*map`, BWX variants, inclusion of `asm/io_trivial.h`.
- Dependencies: chipset-specific address map constants like `IDENT_ADDR`, Alpha byte-manipulation helpers (`__kernel_extbl`, `__kernel_inswl`, etc.), optional `CONFIG_ALPHA_PYXIS`.
- Integration role: hardware abstraction for a major family of Alpha core-logic chipsets, providing MMIO/PIO translation and machine-check data structures.
- Risks: sparse-space accesses are highly nontrivial and encode transfer width into address bits; mistakes here corrupt device I/O semantics. Choice between dense/sparse/BWX paths is platform critical.
- Study notes: this is one of the most ABI/hardware-dense headers in the subset; understand the address-encoding comment before reading the inline accessors.
