# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx93-pinfunc.h

Source group: `group-000722-989ec83ccc1a`
Grouped report: `Docs/researches/groups/group-000722-989ec83ccc1a_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx93-pinfunc.h`

Purpose: equivalent pin multiplexing header for i.MX93. It serves the same DTS-facing role as the i.MX91 file: stable symbolic names for raw mux/config/input tuples.

Important symbols/configuration:
- `MX93_PAD_*__*` macros again encode `<mux_reg conf_reg input_reg mux_mode input_val>`.
- The file is broad but regular: alternate functions cover GPIO, LPI2C, LPUART, LPSPI, TPM, PDM, SAI, USDHC, ENET, CAN, SPDIF, MQS, FLEXIO, JTAG.
- Notable encoding detail: some `mux_mode` values are not small sequential alternates (`0x10`, `0x11`, `0x16` appear repeatedly), so consumers must treat these as opaque hardware values, not enum ordinals.
- Symbol naming is slightly normalized relative to i.MX91 in places (`GPIO2_IO00`, `MEDIAMIX_CAM_DATA00`, `FLEXIO1_FLEXIO00`), which matters for grep-based comparison.

Dependencies/integration role:
- Consumed by DTS/pinctrl definitions for i.MX93 boards.
- Couples directly to the SoC pin controller’s mux register map and daisy-chain input selection registers.

Risks:
- Numeric compatibility matters more than naming; even harmless-looking renames can break downstream DTS includes.
- Cross-SoC copy/paste is dangerous: the structure matches i.MX91, but addresses, mux modes, and input select registers differ.
- Inconsistent naming across functions (`ENET1_*` vs `ENET_QOS_*`, `S400_UART_*`) can hide semantic differences when auditing board pinmux.

Study notes:
- This file looks like generated silicon description data.
- The fastest way to understand it is by pattern: fixed pad offset progression, repeated alternate-function slots, sparse nonzero `input_reg` only for input-capable routes.
- When comparing to i.MX91, focus on register/value deltas and added/removed functions rather than line-by-line naming.
