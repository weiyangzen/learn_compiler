# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm281xx.c

Source group: `group-002994-7daea1f0c1bf`
Grouped report: `Docs/researches/groups/group-002994-7daea1f0c1bf_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm281xx.c`
- Broadcom BCM281xx/BCM21664 pinctrl driver. It supports two related hardware descriptions through one implementation, selected by OF match data in `struct bcm281xx_pinctrl_info`.
- The file is data-heavy: long pin-number enums, `pinctrl_pin_desc` arrays for both BCM281xx and BCM21664, per-SoC “all pins can be ALTn” function tables, and per-SoC `regmap_config` plus `bcm281xx_pinctrl_info` descriptors. Groups are modeled per-pin, not bus-wide.
- Runtime structure centers on `struct bcm281xx_pinctrl_data` holding `reg_base`, `regmap`, device pointer, and selected SoC info. `bcm281xx_pinmux_set()` programs the function-select field (`BCM281XX_PIN_REG_F_SEL_MASK/SHIFT`) for a single pin/group and optionally unlocks/relocks BCM21664 pins around the write.
- Pin configuration is type-based. `pin_type_get()` reads a small enum from each pin’s `drv_data`, then `bcm281xx_pinctrl_pin_config_set()` dispatches to `bcm281xx_std_pin_update()`, `bcm281xx_i2c_pin_update()`, `bcm21664_i2c_pin_update()`, or `bcm281xx_hdmi_pin_update()` to construct a register value/mask before one `regmap_update_bits()` call. Supported parameters vary by pin type: standard pins allow pull-up/down, slew, input enable, Schmitt, drive strength; I2C pins use either encoded pull-up resistance or a BCM21664-specific reduced model; HDMI pins only handle slew and input enable.
- BCM21664 adds access-lock handling via `BCM21664_WR_ACCESS_OFFSET`, a password register, and five lock banks. `bcm21664_pinctrl_lock_all()` locks everything at probe, while `bcm21664_pinctrl_set_pin_lock()` toggles an individual pin’s lock bit before and after mux/config writes.
- Integration role: the driver uses standard Linux pinctrl ops, pinconf DT mapping helpers, MMIO-backed regmap, and built-in platform-driver registration with OF compatibles `brcm,bcm11351-pinctrl` and `brcm,bcm21664-pinctrl`.
- Risks and study notes: `pin_config_get` is unimplemented (`-ENOTSUPP`), so the interface is effectively write-only. The file uses one static global `bcm281xx_pinctrl_pdata`, which implies a single shared driver instance model in this visible code. Per-pin group semantics mean every function claims every pin name as a group, so the real mux meaning is entirely encoded by the function-select field, not by curated peripheral pin groups.
