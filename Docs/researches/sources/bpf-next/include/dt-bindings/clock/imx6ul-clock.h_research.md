# Research: sources/bpf-next/include/dt-bindings/clock/imx6ul-clock.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/imx6ul-clock.h`
i.MX6UL/ULL clock IDs cover the standard PLL and bypass tree plus NAND/GPMI, SAI, SIM, LCDIF, ECSPI, many UARTs, and ULL-only additions (`IMX6ULL_*`). This mixed UL/ULL header is convenient for shared code but risky if a consumer assumes every ID exists on every derivative; study the `IMX6ULL_` tail as a variant extension.
