# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx25-pinfunc.h

Source group: `group-000685-41fc2b8f2ad2`
Grouped report: `Docs/researches/groups/group-000685-41fc2b8f2ad2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx25-pinfunc.h`
- Purpose: i.MX25 pin-function catalog for DTS, including mux register, pad config register, input select register, mux mode, and input daisy value.
- Important symbols: macros are five-cell tuples like `MX25_PAD_*  mux_reg conf_reg input_reg mux_mode input_val`; comments call out silicon/documentation quirks, especially required `SION` cases for ESDHC command pins and wrong reference-manual CAN naming.
- Dependencies: consumed by i.MX25 DTS pinctrl nodes and by the SoC-specific pinctrl driver interpretation of these five cells.
- Integration role: exposes mux options across memory bus, SIM, FEC, CSPI, UART, LCDC, CSI, USB, keypad, SDHC/ESDHC, CAN, and audio pins; compatibility aliases at the end preserve older macro names for out-of-tree users.
- Risks: this header visibly encodes hardware errata/workarounds in macro values, so “simplifying” modes can break SD detection. It also embeds documentation corrections; users who trust the reference manual over this header may pick the wrong function. Alias compatibility macros can mask migration debt.
- Study notes: this is the richest of the visible i.MX headers because it mixes data with rationale. The comments around `SION` and manual mistakes are part of the effective ABI.
