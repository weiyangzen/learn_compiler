## `sources/bpf-next/drivers/pinctrl/renesas/pfc-r8a7796.c`
Purpose: SoC-specific pin controller description for Renesas R-Car Gen3 `r8a7796`, also reused for `r8a774a1`, `r8a77960`, and `r8a77961`. The file is almost entirely declarative: it maps pins to GPIO/function selectors, multiplexed peripheral routes, drive-strength/pull/bias settings, and MMIO register layouts consumed by the Renesas `sh_pfc` core.

Important symbols/configuration:
- `CFG_FLAGS` enables drive-strength and pull-up/down config on most pins; some GP banks also get `SH_PFC_PIN_CFG_IO_VOLTAGE_18_33`.
- `CPU_ALL_GP` / `CPU_ALL_NOGP` define the full pin inventory, split between GPIO-backed pins and dedicated non-GPIO pins.
- `PINMUX_GPSR`, `PINMUX_IPSR`, `PINMUX_MOD_SELS`, `PINMUX_STATIC`, and `PINMUX_PHYS` build the enum space and `pinmux_data[]` mapping tables. `GPSR*` macros describe GPIO/function ownership, `IP*` macros describe 4-bit mux fields, and `MOD_SEL*` macros describe secondary selector registers needed for peripherals with multiple routing variants.
- `pinmux_groups` and `pinmux_functions` are the main integration tables. Common groups/functions cover audio, AVB, CAN/CAN-FD, DU, HSCIF/SCIF, I2C, MSIOF, PWM, QSPI, SDHI, SSI, TMU/TPU, USB, VIN. Automotive-only DRIF/MLB groups are compiled in only for `CONFIG_PINCTRL_PFC_R8A77960` or `CONFIG_PINCTRL_PFC_R8A77961`.
- `pinmux_config_regs[]`, `pinmux_drive_regs[]`, `pinmux_bias_regs[]`, and `pinmux_ioctrl_regs[]` provide the register ABI: GPSR at `0xe6060100+`, IPSR at `0xe6060200+`, drive control at `0xe6060300+`, bias at `0xe6060400+`, module select at `0xe6060500+`, plus `POCCTRL`/`TDSELCTRL`.
- `r8a7796_pin_to_pocctrl()` is the main custom logic. It only maps POCCTRL bits for `GP3[0:11]` and `GP4[0:17]`; other pins return `-EINVAL`.

Dependencies:
- Direct includes are minimal: Linux headers plus `"sh_pfc.h"`.
- The file depends heavily on `sh_pfc` macros/types such as `PINMUX_CFG_REG`, `SH_PFC_PIN_GROUP`, `SH_PFC_FUNCTION`, `RCAR_GP_PIN`, `PINMUX_IPSR_MSEL`, `rcar_pinmux_get_bias`, and `rcar_pinmux_set_bias`.
- Peripheral route selection is coupled to Kconfig symbols: the exported `const struct sh_pfc_soc_info` differs by `CONFIG_PINCTRL_PFC_R8A774A1`, `CONFIG_PINCTRL_PFC_R8A77960`, and `CONFIG_PINCTRL_PFC_R8A77961`.

Integration role:
- This is the board-independent SoC database the generic Renesas pinctrl driver uses to expose pin groups/functions to DT and to program mux/drive/bias registers.
- The exported descriptors are `r8a774a1_pinmux_info`, `r8a77960_pinmux_info`, and `r8a77961_pinmux_info`; all share the same core tables and ops, with the automotive variants extending group/function counts to include DRIF/MLB.

Risks:
- The file is large and table-driven, so correctness depends on strict consistency across enums, `pinmux_data[]`, group arrays, function arrays, and register tables. A one-entry ordering mistake can silently remap hardware.
- Many pins are intentionally overloaded across subsystems; route conflicts are encoded only by shared mux alternatives, so review must track overlaps manually.
- `groups = pinmux_groups.common` with `nr_groups = common + automotive` relies on the struct layout being contiguous; it is valid C here but easy to break if the container layout changes.
- `r8a7796_pin_to_pocctrl()` supports only a subset of pins for POCCTRL, so any later attempt to apply I/O voltage control elsewhere will fail through `-EINVAL`.

Study notes:
- Read this file in layers: pin inventory/enums first, then `pinmux_data[]` for actual mux alternatives, then named `*_pins`/`*_mux` arrays, then `pinmux_groups`/`pinmux_functions`, and finally register tables.
- `PINMUX_IPSR_GPSR` means a direct mux choice; `PINMUX_IPSR_MSEL` adds a `MOD_SEL` dependency; `PINMUX_IPSR_PHYS(_MSEL)` covers shared “physical” I2C pins that need `I2C_SEL_*`.
- The SoC variants differ less by pin definitions than by which function families are exposed at build time.
