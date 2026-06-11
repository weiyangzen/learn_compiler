# Research: sources/bpf-next/arch/arm/boot/dts/nxp/vf/vf610-pinfunc.h

Source group: `group-000690-de23b8b082c2`
Grouped report: `Docs/researches/groups/group-000690-de23b8b082c2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/vf/vf610-pinfunc.h`
- Purpose: Vybrid VF610 pad mux binding header for DTS pinctrl nodes.
- Important symbols/configuration: Defines alternate function constants `ALT0`..`ALT7`, then macros expanding to 4-cell tuples `<mux_reg input_reg mux_mode input_val>`. Names are `VF610_PAD_<pad>__<function>`. The file covers GPIO, RMII/ENET, DCU/LCD, MLB, trace/JTAG, SAI/ESAI, UART, I2C, DSPI/QSPI, ESDHC, VIU, DDR pads, and boot/source-control signals.
- Dependencies: Standalone guarded include; used by DTS files targeting VF610 and interpreted by the VF610 pinctrl binding/driver.
- Integration role: Converts board wiring into stable symbolic mux selections. The dedicated `ALT*` macros improve readability versus raw mode numbers.
- Risks and study notes: Input select registers are optional per tuple, so `0x000` can mean “no daisy” rather than “invalid.” Some entries expose the same functional signal on multiple pads with distinct `input_val`s; tracing UART/I2C conflicts requires paying attention to both mux mode and input select. DDR pad macros at the end are fixed-function and document register coverage rather than real mux choices.
