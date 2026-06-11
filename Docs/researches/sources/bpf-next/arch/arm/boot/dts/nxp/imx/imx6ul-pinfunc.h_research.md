# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6ul-pinfunc.h

Source group: `group-000689-da187e094979`
Grouped report: `Docs/researches/groups/group-000689-da187e094979_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx6ul-pinfunc.h`
Purpose: master pad-mux constant table for i.MX6UL. Every `#define` encodes one alternate function for one pad as a 5-field tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.

Important symbols/configuration: naming is `MX6UL_PAD_<pad>__<function>`. Repeated pad names expose all legal mux targets, including GPIO, UART, I2C, ENET, USDHC, LCDIF, CSI, ECSPI, SAI, NAND, watchdog, clock, and boot/reset paths. `input_reg`/`input_val` distinguish daisy-chain routing for input-capable functions; many output-only functions use `0x0000` there.

Dependencies: this header is self-contained and guarded by `__DTS_IMX6UL_PINFUNC_H`. Its data model assumes downstream DTS consumers understand 5-cell pin tuples.

Integration role: this is the base compatibility layer for board DTS pinctrl data on i.MX6UL-family parts. It is also the direct dependency of `imx6ull-pinfunc.h`, which imports and selectively overrides parts of this table.

Risks: the file is purely declarative, so correctness depends entirely on literal register offsets and selector values. Manual edits are easy to get wrong, especially where one signal has multiple DCE/DTE encodings or nonzero `input_val` selections. Because macros are flat text, duplicate names or silent copy/paste errors would only surface through DTS/runtime behavior.

Study notes: read by pad, not by function. For a given pad, compare all suffixes to see available multiplexing choices; for a given peripheral, search by suffix. Watch for dual UART DCE/DTE mappings and for pads that expose reset/boot/watchdog semantics, since those are higher-risk than ordinary GPIO reuse.
