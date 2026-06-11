# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mm-pinfunc.h

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mm-pinfunc.h`
Purpose: i.MX8MM pinctrl binding header combining electrical-config bitfields with a large mux tuple table. Important symbols are pad config bits like `MX8MM_DSE_*`, `MX8MM_FSEL_*`, `MX8MM_ODE_*`, `MX8MM_PULL_*`, `MX8MM_HYS_*`, `MX8MM_SION`, convenience defaults like `MX8MM_USDHC_DATA_DEFAULT`/`MX8MM_I2C_DEFAULT`, and the tuple contract `<mux_reg conf_reg input_reg mux_mode input_val>`; integration is direct DTS pinmux/padconf authoring, and risks are high if tuple values or electrical flags are mixed incorrectly because they are hardware-facing ABI.
