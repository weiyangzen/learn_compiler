# Research: sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7720.c

Source group: `group-003053-319ed7afc7de`
Grouped report: `Docs/researches/groups/group-003053-319ed7afc7de_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pfc-sh7720.c`
Purpose: static SH7720 pinmux table describing port-level GPIO modes, alternate-function selections, selector bits (`PSELA`..`PSELD`), config-register layouts, and data-register bit mappings for the SH PFC core.

Important symbols/configuration: the `enum` defines GPIO data/input/output/function states per port (`PTA`..`PTV`), selector states for `PSELA/B/C/D`, and named peripheral marks. `pinmux_data[]` ties each mark to a port function state, sometimes additionally requiring selector values like `PSELB_15_14_11`. `pinmux_pins[]` declares GPIO-capable pins, `pinmux_func_gpios[]` exposes all alternate functions, `pinmux_config_regs[]` maps per-port control registers such as `PACR`/`PBCR`, and `pinmux_data_regs[]` maps read/write data registers like `PADR`, `PBDR`, etc.

Dependencies/integration: depends on `sh_pfc.h` and `cpu/sh7720.h`; integration is the older `sh_pfc_soc_info` style via `sh7720_pinmux_info` with function GPIOs rather than pin groups. The file binds many subsystems visible in the marks: BSC, LCDC, AFE, IIC, DAC/ADC, USB, INTC, PCC, HUDI/JTAG, DMAC, SIOF, SCIF, TPU, SIM, MMC, and system-status outputs.

Risks: selector coupling is dense and easy to misread because the same pin can switch between unrelated peripherals through shared `PSELA`/`PSELB`/`PSELC`/`PSELD` bits. Some ports support only input or limited output modes (`PTE6`, `PTF*`, etc.), so assumptions based on neighboring ports will be wrong. There is also an apparent register-address anomaly in `pinmux_data_regs[]`: `PDDR` is listed at `0xa4050126` while nearby data registers are in the `0xa405014x` range, which is worth verifying against the hardware manual rather than assuming it is a typo.

Study notes: unlike SH73A0, this file is compact and port-centric. Start with per-port sections in `pinmux_data[]`, then cross-check selector-controlled alternates with the `PSEL*` enum values and `PINMUX_CFG_REG` entries. Peripheral meaning is easier to recover from `pinmux_func_gpios[]` than from the raw enum alone.
