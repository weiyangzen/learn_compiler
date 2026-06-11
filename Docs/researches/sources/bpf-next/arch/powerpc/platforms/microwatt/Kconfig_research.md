# Research: sources/bpf-next/arch/powerpc/platforms/microwatt/Kconfig

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/microwatt/Kconfig`
Purpose: Kconfig entry for the Microwatt FPGA SoC platform.

Important symbols/configuration: `CONFIG_PPC_MICROWATT` for `PPC_BOOK3S_64`, selecting native XICS/ICP/ICS, 16550 udbg, and common clock.

Dependencies: Kconfig only.

Integration role: enables a lean 64-bit Book3S platform with XICS interrupts instead of MPIC.

Risks: minimal here; selected interrupt stack drives later code assumptions.

Study notes: the native XICS selects explain why Microwatt files are much smaller than MPIC-heavy platforms.
