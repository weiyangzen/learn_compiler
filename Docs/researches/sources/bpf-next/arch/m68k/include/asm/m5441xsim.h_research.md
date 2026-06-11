# Research: sources/bpf-next/arch/m68k/include/asm/m5441xsim.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/m5441xsim.h`
Purpose: register/IRQ map for ColdFire 5441x, including three interrupt controllers, PITs, many UARTs/I2Cs, dual FECs, RTC, GPIO, DSPI, eDMA, SDHC, and FlexCAN. Important symbols are `IOMEMBASE/IOMEMSIZE`, `MCFINT0/1/2_*` source numbers, derived `MCF_IRQ_*` values, and broad peripheral base constants. Integration role is the central SoC descriptor for a feature-rich ColdFire part. Risks/study notes: this header mixes controller-local source numbers with Linux IRQ bases across three controllers, so interrupt mapping mistakes are an obvious study target.
