# Research: sources/bpf-next/arch/powerpc/platforms/embedded6xx/holly.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/embedded6xx/holly.c`
Purpose: machine support for IBM PPC750GX/CL evaluation boards using the TSI108 bridge.

Important symbols/configuration: PCI bridge remap in `holly_remap_bridge()`, `holly_init_pci()`, MPIC+PCI cascade IRQ setup in `holly_init_IRQ()`, restart via `rfi` back to firmware, and machine-check recovery for PCI config faults.

Dependencies: TSI108 CSR/PCI/IRQ helpers, MPIC, OF, exception tables, MMU declarations.

Integration role: board-specific adaptation of the TSI108 bridge into Linux’s PCI and interrupt frameworks.

Risks: extensive hard-coded bridge register programming and physical addresses (`HOLLY_PCI_CFG_PHYS`). Restart path mutates bridge routing then jumps to firmware with handcrafted SRR0/SRR1. IRQ init has early returns that can leak OF node refs on error paths.

Study notes: `ppc750_machine_check_exception()` is notable: it only recovers faults covered by exception tables and clears TSI108 PCI config errors.
