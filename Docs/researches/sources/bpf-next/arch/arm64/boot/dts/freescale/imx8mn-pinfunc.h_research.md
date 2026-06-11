# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mn-pinfunc.h

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mn-pinfunc.h`
Purpose: i.MX8MN mux binding table for DTS, using the same `<mux_reg conf_reg input_reg mux_mode input_val>` tuple scheme but without the extra pad-config helper macros shown in the i.MX8MM header. Integration is with i.MX8MN pinctrl nodes across Ethernet, USDHC, audio, UART, QSPI, PDM, and CoreSight use cases; the main study note is that alternate-function density is high, so board DTS review should verify both mux mode and input select values, not just signal names.
