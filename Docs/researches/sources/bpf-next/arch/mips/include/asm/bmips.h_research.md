# Research: sources/bpf-next/arch/mips/include/asm/bmips.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/bmips.h`
Purpose: BMIPS register definitions, SMP registration helpers, reset vectors, and ZSCM accessors. Key symbols: `BMIPS_GET_CBR()`, many `BMIPS_*` register offsets, `register_bmips_smp_ops()`, `bmips_read_zscm_reg()`, `bmips_write_zscm_reg()`. Dependencies/integration: ties CPU type detection to platform SMP ops and uses cache operations plus CP0 data registers for some MMIO-style accesses. Risks/study: helpers are deeply tied to Broadcom BMIPS implementation details and require exact cache/hazard sequencing.
