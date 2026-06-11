# Research: sources/bpf-next/include/linux/gpio/driver.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpio/driver.h`
- Purpose: primary gpiolib driver-facing header defining `struct gpio_chip`, embedded IRQ support via `struct gpio_irq_chip`, pin-range helpers, registration APIs, and GPIO-device/query helpers.
- Important symbols/config: `gpio_chip` callback surface covers request/free, direction, value IO, config, `to_irq`, debug, pin ranges, timestamping, DT translation; `gpio_irq_chip` adds irqchip/domain hierarchy, parent IRQ mapping, valid-mask handling, nested-threaded/cascaded parent wiring, and saved irq callbacks. Many fields are gated by `CONFIG_GPIOLIB_IRQCHIP`, `CONFIG_IRQ_DOMAIN_HIERARCHY`, `CONFIG_OF_GPIO`, `CONFIG_PINCTRL`, `CONFIG_GPIOLIB`.
- Dependencies/integration: includes IRQ domain/chained IRQ, pinctrl, property/fwnode, cleanup helpers, lockdep, and relies on opaque `gpio_device`/`gpio_desc`. Registration flows through `gpiochip_add_data_with_key()`, `gpiochip_add_data()`, `devm_gpiochip_add_data_with_key()`, and teardown via `gpiochip_remove()`.
- Risks: heavy compile-time feature branching changes semantics substantially; lockdep keys are injected through macros; drivers must honor `can_sleep`, `valid_mask`, and deprecated static `base` behavior; DT/IRQ hierarchy callbacks are ABI-like contracts with gpiolib core.
- Study notes: iteration macros (`for_each_hwgpio*`, `for_each_requested_gpio*`) use cleanup helpers and allocate/free labels per iteration; the stubbed `WARN_ON` fallbacks document unsupported call paths when core configs are off.
