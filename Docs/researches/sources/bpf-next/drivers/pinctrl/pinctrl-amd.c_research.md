# Research: sources/bpf-next/drivers/pinctrl/pinctrl-amd.c

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-amd.c`
Purpose: combined AMD GPIO, pinctrl, pinmux, pinconf, IRQ, suspend, and ACPI wake driver for a memory-mapped GPIO block with optional IOMUX support.

Important symbols/configuration:
- GPIO ops: `amd_gpio_get_direction()`, `amd_gpio_direction_input/output()`, `amd_gpio_get_value()`, `amd_gpio_set_value()`.
- Pinconf: `amd_pinconf_get/set()`, group wrappers, and `amd_gpio_set_config()`; supported params are debounce, pull-up, pull-down, and drive strength.
- IRQ stack: `amd_gpio_irqchip`, `amd_gpio_irq_enable/disable/mask/unmask/set_type/set_wake/eoi()`, `do_amd_gpio_irq_handler()`.
- Pinmux/pinctrl: `amd_pinctrl_ops`, `amd_pmxops`, `amd_set_mux()`, `amd_get_iomux_res()`.
- Power management: suspend/hibernate save/restore plus ACPI s2idle helpers under `CONFIG_PM_SLEEP`, `CONFIG_SUSPEND`, `CONFIG_ACPI`.

Dependencies/integration:
- Registers both a `pinctrl_dev` and a `gpio_chip`; links them via `gpiochip_add_pin_range()`.
- Uses generic DT mapping helper `pinconf_generic_dt_node_to_map_group` when `CONFIG_OF` is enabled.
- Depends heavily on register field definitions and static topology tables from `pinctrl-amd.h`.
- Integrates with ACPI wakeup plumbing via `acpi_register_wakeup_handler()` and optional LPS0 callbacks.

Risks:
- `amd_pinconf_set()` holds `gpio_dev->lock` and on debounce config calls `amd_gpio_set_debounce()`, which does register I/O without taking that lock; safe only because caller already holds it, but the layering is subtle.
- `amd_gpio_irq_set_type()` busy-waits in a tight loop while holding a raw spinlock until `INTERRUPT_ENABLE` reads back set; that is a deliberate hardware workaround but has latency/lockup risk if hardware misbehaves.
- `amd_gpio_irq_set_wake()` logs failures from `enable_irq_wake()` / `disable_irq_wake()` but always returns `0`, hiding wake setup failure from callers.
- Group config get/set treats the first pin as representative for reads and returns `-ENOTSUPP` on any per-pin failure during writes, without partial progress reporting.

Study notes:
- The driver is architected around one 32-bit register per GPIO pin (`base + pin * 4`) plus a few global wake-status registers.
- Optional IOMUX exposure is runtime-detected from a `"pinctrl-resource-names"` resource named `"iomux"`; without it, the driver becomes GPIO/pinconf-only.
