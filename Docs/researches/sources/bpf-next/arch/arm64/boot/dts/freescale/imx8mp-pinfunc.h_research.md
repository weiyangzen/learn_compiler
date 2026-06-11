# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mp-pinfunc.h

Source group: `group-000721-6436ef9401df`
Grouped report: `Docs/researches/groups/group-000721-6436ef9401df_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mp-pinfunc.h`
- Purpose: SoC-specific pin multiplexing header for i.MX8MP DTS files. It defines pad-control bitfields plus a large generated mapping from pad/function names to the tuple `<mux_reg conf_reg input_reg mux_mode input_val>`.
- Important symbols/configuration: Early macros encode pad control values such as `MX8MP_DSE_X1..X6`, `MX8MP_FSEL_FAST/SLOW`, `MX8MP_ODE_ENABLE`, pull, hysteresis, `MX8MP_PULL_ENABLE`, and force-input `MX8MP_SION`. Composite defaults like `MX8MP_USDHC_DATA_DEFAULT` and `MX8MP_I2C_DEFAULT` are ready-made pad configs for common buses.
- Dependencies: Intended for inclusion from Freescale/NXP arm64 device trees that feed these tuples into the i.MX pinctrl binding/macros. Symbol names are tightly coupled to the i.MX8MP mux register map and input-select daisy-chain registers.
- Integration role: Each `MX8MP_IOMUXC_*` macro binds one physical pad to one alternate function, covering GPIO, USDHC, ENET/ENET_QOS, I2C, UART, ECSPI, SAI/AUDIOMIX, SPDIF, HDMI, CAN, PCIe clock request, watchdog, trace/debug, and boot/clock outputs. The `conf_reg` field makes this header suitable for both mux selection and pad electrical tuning in DTS pin groups.
- Risks: This is effectively a hardware ABI table; a wrong register offset, mux mode, or `input_val` silently misroutes signals. Similar-looking entries across functions and daisy indices are easy to misuse, and the helper defaults are bus-specific rather than universally safe. Cross-SoC reuse is unsafe because naming and tuple contents differ from other i.MX8 variants.
- Study notes: Read entries as “pad + alternate function -> register programming.” Names before `__` identify the pad, names after `__` the selected peripheral signal. Nonzero `input_reg` entries usually indicate an input daisy selector that matters for receive-capable signals; `0x000` means no extra input select is needed.
