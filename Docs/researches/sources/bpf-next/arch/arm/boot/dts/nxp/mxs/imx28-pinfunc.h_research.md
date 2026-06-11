# Research: sources/bpf-next/arch/arm/boot/dts/nxp/mxs/imx28-pinfunc.h

Source group: `group-000690-de23b8b082c2`
Grouped report: `Docs/researches/groups/group-000690-de23b8b082c2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/mxs/imx28-pinfunc.h`
- Purpose: i.MX28 pinctrl binding constant table, analogous to the i.MX23 header but for the larger i.MX28 pad set.
- Important symbols/configuration: Includes `mxs-pinfunc.h`. Macro names are `MX28_PAD_<pad>__<function>`, with values using the same compact encoded scheme. The surface is broader: GPMI, LCD, SSP0-3, AUART0-4, PWM, SAIF, I2C, SPDIF, ENET0/1, EMI/DDR, CAN, ETM/JTAG, and GPIO banks.
- Dependencies: Shared electrical property constants come from `mxs-pinfunc.h`; DTS files use these symbols in board pinctrl declarations.
- Integration role: This is the SoC-specific mux map that board `.dts` files need to convert peripheral wiring into pinctrl data.
- Risks and study notes: The header mixes primary functions, alternates, and GPIO aliases densely, so collisions or copy/paste mistakes are easy. Some names reflect hardware signal renaming between mux domains, e.g. SSP/SAIF/ENET event reuse; that matters when tracing why a board chose a non-obvious pad. Treat it as generated binding data.
