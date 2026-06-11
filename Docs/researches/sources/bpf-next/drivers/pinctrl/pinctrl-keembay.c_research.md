# Research: sources/bpf-next/drivers/pinctrl/pinctrl-keembay.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-keembay.c`
- Purpose: Intel Keem Bay pinctrl + pinmux + GPIO + GPIO IRQ driver. It owns a large static per-pin mux table (`keembay_pins`), exposes one pin group per pin, builds global pin functions dynamically, and registers a gpiochip with chained parent IRQ handling.
- Important symbols/config: register offsets and bitfields (`KEEMBAY_GPIO_*`), `struct keembay_pinctrl`, `struct keembay_gpio_irq`, `keembay_set_mux()`, pinconf helpers for pull/drive/slew/Schmitt, and the inversion workaround (`keembay_gpio_invert()`) used to emulate falling-edge / low-level triggers the IP lacks natively.
- Dependencies/integration: Linux generic pinctrl/pinmux/pinconf helpers, `gpio_chip`, platform MMIO resources 0/1, optional parent IRQs from `platform_get_irq_optional()`, and DT property `ngpios`. Probe order is pinctrl register -> groups -> functions -> gpiochip.
- Risks/study notes: `keembay_gpio_restore_default()` appears wrong (`val &= FIELD_PREP(..., 0)` clears the whole register, not just invert bits); `keembay_gpio_irq_enable()` calls `keembay_find_free_slot(kpc, src)` before checking `src < 0`; the driver uses `keembay_pins` directly instead of `kpc->soc->pins` in several places, weakening SoC-data abstraction.
