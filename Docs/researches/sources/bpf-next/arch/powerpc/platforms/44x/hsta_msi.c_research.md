# Research: sources/bpf-next/arch/powerpc/platforms/44x/hsta_msi.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/hsta_msi.c`
Purpose: MSI backend for 4xx systems where HSTA generates interrupts on aligned MMIO writes.
Key symbols/config: global `struct ppc4xx_hsta_msi`, `hsta_setup_msi_irqs()`, `hsta_teardown_msi_irqs()`, bitmap allocation, OF match `"ibm,hsta-msi"`.
Dependencies/integration: plugs into PHB `controller_ops`, uses `msi_bitmap`, OF IRQ parsing, PCI MSI message programming, and a dedicated HSTA MMIO resource.
Risks/study notes: implementation is singleton/global, so multiple controllers are not represented independently here; teardown assumes every associated IRQ maps back through `irq_map`, enforced with `BUG_ON`.
