# Research: sources/bpf-next/arch/powerpc/platforms/chrp/Kconfig

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/Kconfig`
Purpose: platform selection for 32-bit CHRP machines.

Important symbols/configuration: `CONFIG_PPC_CHRP` depends on `PPC_BOOK3S_32`, defaults `y`, and selects RTAS, MPIC, i8259, indirect PCI, MPC106 support, 16550 udbg, hash MMU, and forced PCI.

Dependencies: Kconfig symbols only.

Integration role: pulls in the CHRP platform code and required subsystems for boot, interrupt routing, firmware calls, and PCI.

Risks: broad `default y` and many `select`s mean enabling CHRP implicitly drags in a specific firmware/interrupt/PCI model.

Study notes: the selected symbols explain later code assumptions: RTAS availability, OpenPIC/i8259 coexistence, and classic 32-bit hash MMU.
