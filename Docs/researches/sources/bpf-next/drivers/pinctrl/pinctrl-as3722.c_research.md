# Research: sources/bpf-next/drivers/pinctrl/pinctrl-as3722.c

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-as3722.c`
Purpose: ams AS3722 PMIC pinctrl + GPIO driver for eight multifunction GPIO pins, with software-tracked pinconf state and I2C/SPI register updates via the parent MFD.

Important symbols/configuration:
- Static pin/group/function model: each pin is its own group (`as3722_pingroups[]`), and each function in `as3722_pin_function[]` is available on all groups with a specific `mux_option`.
- `struct as3722_pctrl_info` is the central runtime object, including cached `gpio_control[]` state (`mode_prop`, `io_function`).
- Pinmux ops program `AS3722_GPIOn_CONTROL_REG()` via `as3722_update_bits()` and may force output mode for some special-output functions.
- Pinconf ops support pull-up, pull-down, high-impedance, open-drain, and bias-disable by mutating cached `mode_prop`; actual direction-dependent register mode is chosen later by `as3722_pinctrl_gpio_set_direction()`.
- GPIO ops use parent-chip register accessors (`as3722_read()`, `as3722_update_bits()`), and GPIO-to-IRQ maps lines through `as3722_irq_get_virq()`.

Dependencies/integration:
- Relies on the AS3722 MFD parent (`struct as3722`) and its register helper APIs/macros from `<linux/mfd/as3722.h>`.
- Uses generic DT map helper `pinconf_generic_dt_node_to_map_pin`.
- Registers both pinctrl and gpiochip from a platform child device, inheriting firmware node from the parent with `device_set_node()`.

Risks:
- Pinconf state is largely cached in `gpio_control[]`; if boot firmware or another kernel path changes hardware state directly, the cache may drift.
- `PIN_CONFIG_BIAS_PULL_PIN_DEFAULT` is accepted in `set` but ignored.
- `as3722_pinctrl_gpio_request_enable()` only rejects non-GPIO use when `io_function` is nonzero, so function selector `0` is treated as free even if other mode bits are active.
- No explicit synchronization is visible around `gpio_control[]` cache updates.

Study notes:
- The driver separates “logical pin properties” from “actual direction/mode register encoding,” which is why pinconf only edits `mode_prop`.
- Because this is a PMIC GPIO block, `.can_sleep = true` is set on the gpiochip.
