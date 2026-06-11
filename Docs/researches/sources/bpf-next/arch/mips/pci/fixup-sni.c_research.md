# Research: sources/bpf-next/arch/mips/pci/fixup-sni.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-sni.c`
- Purpose: SNI board-family IRQ routing tables for multiple machine variants.
- Key symbols/config: large static slot/pin tables (`irq_tab_rm200`, `irq_tab_rm300d/e`, `irq_tab_pcit`, `irq_tab_pcit_cplus`), runtime board-type dispatch via `sni_brd_type`, and `is_rm300_revd()` to distinguish RM300 revisions.
- Dependencies/integration: depends on SNI board-type globals and IRQ constants from platform headers.
- Risks/study notes: `pcibios_map_irq()` mutates `slot` for one broken CPLUS wiring case by walking up `dev->bus->self`; that ancestry-dependent fixup is the subtle part.
