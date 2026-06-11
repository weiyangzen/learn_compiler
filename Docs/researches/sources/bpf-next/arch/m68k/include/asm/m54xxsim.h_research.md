# Research: sources/bpf-next/arch/m68k/include/asm/m54xxsim.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/m54xxsim.h`
Purpose: SoC register map for ColdFire 547x/548x system integration, covering interrupt controller, UARTs, slice timers, GPIO, EPORT, pin mux, and I2C. Important symbols are `MCFICM_INTC0`, `MCFINTC_*` offsets, `MCF_IRQ_*` values, `MCFSLT_TIMER*`, GPIO aliases, and pinmux helpers such as `MCF_PAR_PSC_*`. Integration role is the main hardware-description header paired with `m54xxacr.h`/`m54xxpci.h`. Risks/study notes: PSC pin fields and GPIO IRQ base math are easy to misread; note that `FPUTYPE` and `IOMEMBASE` are also established here.
