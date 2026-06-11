# Research: sources/bpf-next/arch/m68k/include/asm/m527xsim.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/m527xsim.h`
Purpose: SIM definitions for ColdFire 5270/5271 and also conditional 5275-specific pieces. Important symbols are two interrupt-controller spaces, two vector bases (`MCFINT_VECBASE`, `MCFINT2_VECBASE`), `MCF_IRQ_*` definitions for UART/FEC/QSPI/PIT/I2C, and large conditional GPIO/pinmux blocks for `CONFIG_M5271` vs `CONFIG_M5275`. Integration role is a shared header for related but non-identical SoCs. Risks/study notes: heavy config branching means the meaning of many macros depends on exact CPU selection; study with the relevant config in mind.
