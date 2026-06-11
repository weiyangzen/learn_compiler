# Research: sources/bpf-next/arch/sh/boards/mach-highlander/irq-r7780rp.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-highlander/irq-r7780rp.c`
Purpose: interrupt-controller setup for the R7780RP-1 board. Important symbols: same pattern as the MP file, but includes `PCI_A`..`PCI_D` and deliberately maps them to CPU vectors `65`..`68` with a “dirty” overwrite comment; detection is `__raw_readw(0xa5000600)`. Dependencies/integration: exports `highlander_plat_irq_setup()` for common board setup. Risks/study: reusing CPU vector numbers for board PCI interrupts is explicitly hacky and worth checking if IRQ interactions change.
