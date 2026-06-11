# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mq-pinfunc.h

Source group: `group-000721-6436ef9401df`
Grouped report: `Docs/researches/groups/group-000721-6436ef9401df_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mq-pinfunc.h`
- Purpose: Pin-function table for i.MX8MQ device trees. Unlike the i.MX8MP header, this file is almost entirely a mux database and documents the tuple `<mux_reg conf_reg input_reg mux_mode input_val>` without separate pad-control helper constants.
- Important symbols/configuration: All exported symbols follow `MX8MQ_IOMUXC_<PAD>_<FUNCTION>` naming, for example GPIO, ENET1 RGMII, USDHC1/2, RAWNAND/QSPI, SAI1/2/3/5, SPDIF, ECSPI1/2, I2C1-4, UART1-4, PCIe clock request, Coressight trace, boot config, and a `TPSMP_*` debug/monitoring signal family. Terminal entries like `MX8MQ_IOMUXC_TEST_MODE`, `BOOT_MODE0/1`, and JTAG pads expose non-muxed special pads.
- Dependencies: Consumed by i.MX8MQ DTS pinctrl definitions. The values embed both mux offsets and pad config register offsets, so downstream DTS code can combine these IDs with per-pad control words supplied elsewhere.
- Integration role: Provides the canonical mapping layer between board DTS intent and the SoC mux fabric. Compared with `imx8mp-pinfunc.h`, the file appears leaner on convenience macros and exposes more raw functional options and observability/test signals directly in the symbol table.
- Risks: Because there are no local electrical-config helpers here, users must source pad-control values externally and pair them correctly with these mux IDs. Several signals have DCE/DTE UART variants and alternate daisy values; selecting the wrong variant can break RX/TX routing without obvious compile-time failure. Debug/test-only alts (`OBSERVE`, `TEST_TRIG`, `TPSMP`, `BOOT_CFG`) increase the chance of accidental misuse on board files.
- Study notes: The symbol naming is the main guide. `input_reg` often stays `0x000` for output-only paths, while receive paths and daisy-selected inputs use nonzero selectors. The presence of many boot/config/debug alternates suggests this header is useful not just for peripheral bring-up but also for low-level validation and silicon diagnostics.
