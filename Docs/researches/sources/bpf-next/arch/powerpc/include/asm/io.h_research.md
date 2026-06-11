# Research: sources/bpf-next/arch/powerpc/include/asm/io.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/io.h`
- Purpose: core PowerPC MMIO/PIO API, including low-level accessors, higher-level Linux I/O wrappers, indirect-PIO hook support, ioremap declarations, and address conversion helpers.
- Important symbols: base variables `_IO_BASE`, `_ISA_MEM_BASE`, `PCI_DRAM_OFFSET`, low-level `in_*` / `out_*` MMIO generators, stream ops `_ins*`/`_outs*`, `readb/readw/readl/...`, PIO accessors `inb/outb/...`, hook table `struct ppc_pci_io`, `ioremap*()`, `virt_to_phys()`, `phys_to_virt()`, PPC32 `virt_to_bus()/bus_to_virt()`, bit helpers `setbits*`, `clrsetbits*`.
- Dependencies/integration: depends on architecture barriers, endianness, EEH, optional indirect PIO, PCI ISA bridge state, generic IO header, and platform-specific ioremap backends.
- Risks/study notes: this is a foundational header with many config forks. MMIO accessors include `sync`/`isync` ordering and set pending MMIO writebacks. PPC32 PIO has machine-check recovery paths; PPC64 exposes separate real-mode raw accessors.
