# Research: sources/bpf-next/arch/mips/pci/fixup-cobalt.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-cobalt.c`
- Purpose: Cobalt Qube/Raq board-specific PCI fixups, IRQ routing, and chipset quirks.
- Key symbols/config: early/header fixups adjust GT64111 class code, latency/cache settings, retry timeout registers, VIA IDE config, and board-ID extraction. `cobalt_board_id` selects among `irq_tab_qube1`, `irq_tab_cobalt`, and `irq_tab_raq2`.
- Dependencies/integration: uses PCI fixup framework (`DECLARE_PCI_FIXUP_*`), GT64120 MMIO macros, board-local IRQ constants, and runtime PCI config writes.
- Risks/study notes: slot-indexed IRQ tables assume board wiring exactly; the Galileo timeout workaround is safety-critical per comments. Study the board-ID path first, because IRQ routing depends on it globally.
