# Research: sources/bpf-next/arch/mips/pci/fixup-rbtx4927.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-rbtx4927.c`
- Purpose: IRQ swizzle logic for Toshiba RBTX4927.
- Key symbols/config: `rbtx4927_pci_map_irq()` rotates pin numbers differently for CardBus slot A23 vs backplane, and optionally for PICMG mode via `txx9_pci_option`.
- Dependencies/integration: depends on TXX9/TX4927 slot-numbering macros and board IRQ constants.
- Risks/study notes: no generic `pcibios_*` wrappers here; this looks intended for explicit use by board setup code. Swizzle math is compact but board-topology specific.
