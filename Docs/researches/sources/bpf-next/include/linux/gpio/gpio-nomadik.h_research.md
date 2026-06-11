# Research: sources/bpf-next/include/linux/gpio/gpio-nomadik.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpio/gpio-nomadik.h`
- Purpose: SoC-specific GPIO/pinctrl ABI for Nomadik/DB8500-family hardware.
- Important symbols/config: register offsets (`NMK_GPIO_*`), pull/sleep enums, `struct nmk_gpio_chip` state including cached interrupt/pull/EMI state, alternate-function constants `NMK_GPIO_ALT_*`, PRCM GPIOCR metadata structs, pinctrl description structs (`nmk_function`, `nmk_pingroup`, `nmk_pinctrl_soc_data`).
- Dependencies/integration: ties `gpio_chip`, pinctrl descriptors/groups, platform device, firmware nodes, clocks, debugfs; exposes cross-subsystem helpers used by both gpio and pinctrl implementations (`nmk_gpio_populate_chip()`, `__nmk_gpio_make_output()`, `__nmk_gpio_set_slpm()`).
- Risks: lots of hardware ABI is encoded in constants/bitfields and packed structs; `CONFIG_PINCTRL_*`, `CONFIG_DEBUG_FS`, and `CONFIG_PINCTRL_NOMADIK` alter which entry points/externs exist.
- Study notes: `PRCM_GPIOCR_ALTCX` macro materializes dense alternate-C routing tables; global `nmk_gpio_chips[NMK_MAX_BANKS]` shows pinctrl/gpio code share bank-indexed global state.
