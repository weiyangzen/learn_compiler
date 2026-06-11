# Research: sources/bpf-next/arch/mips/pci/fixup-fuloong2e.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-fuloong2e.c`
- Purpose: Lemote Fuloong 2E/VIA southbridge fixups plus IRQ routing.
- Key symbols/config: `sb_slot` records the southbridge slot dynamically; `pcibios_map_irq()` routes southbridge functions 2/3/5 specially and all others via `LOONGSON_IRQ_BASE + 25 + pin`. Multiple `loongson2e_686b_func*` fixups program ISA/IDE/audio/USB behavior.
- Dependencies/integration: depends on Loongson platform IRQ numbering and VIA/NEC device IDs through PCI fixup registration.
- Risks/study notes: many magic config offsets reflect chipset programming rather than generic PCI logic. Southbridge slot discovery is stateful and affects later IRQ routing.
