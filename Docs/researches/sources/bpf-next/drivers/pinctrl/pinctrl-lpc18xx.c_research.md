# Research: sources/bpf-next/drivers/pinctrl/pinctrl-lpc18xx.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-lpc18xx.c`
- Purpose: NXP LPC18xx/43xx SCU pinctrl driver covering muxing, generic pinconf, analog enable paths, and routing GPIO pins into the pin-interrupt controller.
- Important symbols/config: the large per-pin capability tables built with `LPC_P`/`LPC_N`; function enum/name table; pin-type special cases (`TYPE_HD`, `TYPE_I2C0`, `TYPE_USB1`); custom config `PIN_CONFIG_GPIO_PIN_INT`; and reverse function-to-group map built by `lpc18xx_create_group_func_map()`.
- Dependencies/integration: MMIO SCU resource, input clock enable, `pinconf_generic_dt_node_to_map_pin`, `pinctrl-utils`, built-in platform driver for `nxp,lpc1850-scu`. Each pin is treated as its own pinctrl group.
- Risks/study notes: mux and config writes are mostly unlocked MMIO updates; special analog handling writes fixed config values and separate ENAIO registers; `PIN_CONFIG_GPIO_PIN_INT` is not standard pinconf and directly programs `PINTSEL0/1`, so board DT must match this custom ABI exactly.
