# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_fpe.h

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_fpe.h`
Purpose: FPE public declarations for the STMMAC driver. Important symbols are the support/init/IRQ/fragment-size function prototypes, preemption-class mapping hooks, and external `stmmac_fpe_reg` declarations. It is included by `stmmac_fpe.c` users and by hardware-selection code. Risks/study notes: the header is thin, but it exposes the hardware-specific mapping hook that must be present for FPE to be treated as supported.
