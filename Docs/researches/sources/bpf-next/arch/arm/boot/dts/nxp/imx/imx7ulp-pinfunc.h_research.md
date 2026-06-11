# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx7ulp-pinfunc.h

Source group: `group-000689-da187e094979`
Grouped report: `Docs/researches/groups/group-000689-da187e094979_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx7ulp-pinfunc.h`
Purpose: i.MX7ULP pad mux table. Unlike the other headers, its tuple shape is 4 cells: `<mux_conf_reg input_reg mux_mode input_val>`.

Important symbols/configuration: macros are named `IMX7ULP_PAD_<pad>__<function>` and are organized by port groups (`PTC`, `PTD`, `PTE`, `PTF`). Visible functions cover GPIO-like port pins, TRACE, LPUART, LPI2C, LPSPI, TPM, FXIO, framebuffer/external bus (`FB_*`), SDHC, USB ULPI/OC/PWR/ID, and VIU display/video signals. Some functions have `input_reg` `0x0000`, reflecting output-only or no daisy selection.

Dependencies: self-contained under `__DTS_IMX7ULP_PINFUNC_H`. Consumers must use the 4-cell format documented here; it is not wire-compatible with the 5-cell i.MX6/i.MX7D headers.

Integration role: provides the SoC-specific pad selector constants for i.MX7ULP DTS data, with a different encoding model matching that hardware’s mux controller.

Risks: the changed tuple arity is the main trap. Reusing tooling or DTS fragments written for the 5-cell headers would be wrong. The header also mixes conventional peripheral muxing with FB/VIU/USB ULPI roles on the same pads, so subsystem conflicts are easy to create at board-integration time.

Study notes: first internalize the 4-field format difference. Then read by port bank: `PTC` is heavy on trace/UART/I2C/SPI/FB; `PTD` is storage-focused; `PTE`/`PTF` mix SDHC, serial buses, framebuffer, USB, and VIU. Search for a peripheral prefix like `LPUART6_` or `SDHC1_` to map possible routing choices quickly.
