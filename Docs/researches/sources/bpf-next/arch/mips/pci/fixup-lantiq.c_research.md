# Research: sources/bpf-next/arch/mips/pci/fixup-lantiq.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-lantiq.c`
- Purpose: Lantiq PCI platform hooks.
- Key symbols/config: no-op `pcibios_plat_dev_init()`, OF-driven `pcibios_map_irq()`.
- Dependencies/integration: uses `<linux/of_pci.h>` for IRQ parsing from device tree.
- Risks/study notes: same pattern as ATH79; DT integrity is the real source of truth.
