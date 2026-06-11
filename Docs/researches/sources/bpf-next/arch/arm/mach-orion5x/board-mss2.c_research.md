# Research: sources/bpf-next/arch/arm/mach-orion5x/board-mss2.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/board-mss2.c`
Purpose: Maxtor Shared Storage II extras: PCI init wrapper and custom power-off via soft reset into U-Boot idle behavior. Key symbols are `mss2_pci_map_irq()`, `mss2_pci_init()`, `mss2_power_off()`, and `mss2_init()`. Integration role: legacy machine-specific hooks, with `mss2_init()` also callable from DT flow. Risks/study: “power off” is really a reset-based handoff to bootloader policy, not hardware power removal.
