# Research: sources/bpf-next/arch/mips/pci/fixup-ip32.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-ip32.c`
- Purpose: IRQ swizzle table for SGI IP32/MACE PCI devices.
- Key symbols/config: `irq_tab_mace` maps slot/pin to MACE interrupt lines; `pcibios_map_irq()` is a direct table lookup.
- Dependencies/integration: depends on IP32 interrupt constants from `<asm/ip32/ip32_ints.h>`.
- Risks/study notes: no bounds checking in the mapping helper; assumes enumerated slot/pin values match the documented topology.
