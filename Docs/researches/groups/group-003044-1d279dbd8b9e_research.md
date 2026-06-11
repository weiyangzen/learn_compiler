## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a7794.c`

This is the SoC-specific pin-function controller description for Renesas `r8a7794` and compatible `r8a7745`. It is almost entirely declarative: it enumerates pins, alternate functions, mux groups, register layouts, pull-up/down capabilities, and the exported `sh_pfc_soc_info` instances that the generic Renesas PFC driver consumes.

Important symbols and configuration:
- `CPU_ALL_GP` / `CPU_ALL_NOGP` generate the raw GPIO and non-GPIO pin inventory, including per-pin capabilities such as `SH_PFC_PIN_CFG_PULL_UP`, `SH_PFC_PIN_CFG_PULL_DOWN`, and `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33`.
- The big `enum` defines the internal IDs for data pins, function selectors, marks, and module-select values (`FN_SEL_*`). These IDs are the glue between the register tables and named groups/functions.
- `pinmux_data[]` is the central mux map: it ties IPSR/GPSR fields to symbolic marks, often with `PINMUX_IPSR_MSEL(...)` where a `MOD_SEL*` bitfield must also be programmed.
- Large blocks of `*_pins[]` and `*_mux[]` arrays describe concrete pin groups for subsystems such as AVB/ETH, CAN, DU, HSCIF/SCIF/SCIFA/SCIFB, I2C, SDHI/MMC, SSI, VIN, USB, TPU, PWM, and QSPI.
- `pinmux_groups[]` and `pinmux_functions[]` expose those groups as Linux pinctrl groups/functions via `SH_PFC_PIN_GROUP(...)` and `SH_PFC_FUNCTION(...)`.
- `pinmux_config_regs[]` models the hardware register layout at fixed MMIO addresses such as `GPSR*`, `IPSR*`, and `MOD_SEL*`; this is ABI-relevant because the generic driver will program these exact addresses and bit widths.
- `pinmux_bias_regs[]` models pull-up/down register bit-to-pin mapping, again by raw MMIO address.
- `r8a7794_pin_to_pocctrl()` maps SD/MMC-capable GP6 pins to `POCCTRL` bits at `0xe606006c`, restricting valid pins to `GP6[0..23]`.
- `r8a7794_pinmux_soc_init()` applies a one-time workaround for `r8a7794 ES1.0` by writing `0x55555500` to `0xe6060068` when `soc_device_match()` hits `r8a7794_tdsel`.
- `r8a7745_pinmux_info` and `r8a7794_pinmux_info` export the final SoC descriptors behind `CONFIG_PINCTRL_PFC_R8A7745` / `CONFIG_PINCTRL_PFC_R8A7794`.

Dependencies and integration role:
- Depends on kernel infrastructure from `<linux/sys_soc.h>` and the Renesas PFC core headers `core.h` and `sh_pfc.h`.
- Integrates as a data provider to the generic SH/R-Car pinctrl driver: the core code will use the tables here to resolve DTS pinmux requests into register writes.
- The two exported `sh_pfc_soc_info` objects indicate one implementation is shared across two SoC configs, with only the exposed `.name` differing.

Risks and notable correctness concerns visible in this file:
- The file is table-heavy and typo-prone; one-bit or one-symbol mistakes silently misroute peripheral pins.
- `scifa4_data_pins[]` uses `RCAR_GP_PIN(4, 12)` for both RXD and TXD, which is suspicious because the mux array names distinct signals. This looks like a likely copy/paste bug.
- In `pinmux_data[]`, `CAN0_RX_C` is registered with `PINMUX_IPSR_MSEL(IP7_8_6, CAN0_RX_C, SEL_CAN0_2)` inside the `/* IPSR5 */` / `IP5_8_6` DU0 block, which is inconsistent with surrounding `IP5_*` entries and worth verifying.
- In `pinmux_data[]` for `IP8_8_6`, the line `PINMUX_IPSR_GPSR(IP8_5_3, AVB_LINK)` also looks inconsistent with the enclosing selector width and likely merits audit.
- Several groups intentionally overlap physically (for example ETH vs AVB vs VIN0, many serial/I2C/SSI alternatives), so board-level mux conflicts are expected and must be resolved by higher-level pinctrl state selection.

Study notes:
- Read this file as four layers: identifier enum -> `pinmux_data[]` symbolic mux map -> `pinmux_groups[]`/group arrays -> `pinmux_config_regs[]` physical register encoding.
- `GPSR` chooses GPIO-vs-function ownership for whole pins; `IPSR` selects among alternate functions; `MOD_SEL*` resolves extra multiplexing where the IPSR choice is still ambiguous.
- The most reusable entry points for understanding runtime behavior are `pinmux_data[]`, `pinmux_config_regs[]`, `pinmux_bias_regs[]`, and the two exported `*_pinmux_info` structs.
