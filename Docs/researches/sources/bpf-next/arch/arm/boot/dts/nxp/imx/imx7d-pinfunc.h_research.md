# Research: sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx7d-pinfunc.h

Source group: `group-000689-da187e094979`
Grouped report: `Docs/researches/groups/group-000689-da187e094979_research.md`

## `sources/bpf-next/arch/arm/boot/dts/nxp/imx/imx7d-pinfunc.h`
Purpose: large i.MX7D pad/function database, again encoded as 5-cell tuples `<mux_reg conf_reg input_reg mux_mode input_val>`.

Important symbols/configuration: macros are split across multiple pad domains, including `LPSR_GPIO1_IOxx` low-power pads and the main SoC pads. Naming stays `MX7D_PAD_<pad>__<function>`. Visible alternatives span GPIO, PWM/FLEXTIMER, watchdog, UART, I2C, ECSPI, ENET, EPDC, LCD, SD, NAND, SAI, FlexCAN, SIM, USB, GPT, and boot/clock signals. Many entries show explicit daisy-chain registers, which is important on parts with many crossbar-style input routes.

Dependencies: self-contained header guarded by `__DTS_IMX7D_PINFUNC_H`. Like the other pinfunc headers, it assumes DTS-side consumers know how to interpret the tuples.

Integration role: central mux description for i.MX7D board/device-tree pin configuration, including both low-power pad bank and the main IOMUXC-controlled pads.

Risks: this file is dense enough that review mistakes are likely. There are many near-duplicate function names differing only by DCE/DTE direction or by ENET1/ENET2 block, and several pads carry high-impact boot/debug/display functions. Because the table is monolithic, SoC-revision deltas are not separated the way they are for 6UL/6ULL.

Study notes: start with the LPSR block to understand the low-power bank, then move to major functional clusters: EPDC/LCD, UART/I2C/SPI, storage, and ENET. Search by suffix when tracing a peripheral, but confirm the input selector because the same signal can appear on multiple pads with different `input_val`s.
