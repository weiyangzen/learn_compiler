# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx95-pinfunc.h

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx95-pinfunc.h`
- Purpose: pin multiplexing binding header for i.MX95; each macro encodes one pad/function choice as a five-cell tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.
- Important symbols/configuration: macros are grouped by pad and expose alternates for JTAG/DAP, GPIO, CAN, LPI2C/LPSPI/LPUART, FLEXIO, ENET/NETC, USDHC, XSPI/FLEXSPI, SAI/PDM, CCM clock outputs, and various mix-domain signals; `input_reg == 0x0000` usually means no daisy-chain select register.
- Dependencies/integration role: consumed by DTS pinctrl nodes that pass the tuple to the i.MX pinctrl driver; register offsets and input select values must match the SoC pinctrl hardware programming model exactly.
- Risks/study notes: this file is pure data but highly ABI-sensitive; wrong `mux_mode` or `input_val` can silently route the wrong peripheral; several signals appear on multiple pads with different daisy selections, so study both function name and input selector, not just the pad label.
