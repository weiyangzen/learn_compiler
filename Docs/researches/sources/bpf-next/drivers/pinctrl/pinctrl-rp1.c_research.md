# Research: sources/bpf-next/drivers/pinctrl/pinctrl-rp1.c

Source group: `group-003022-98773c946d3c`
Grouped report: `Docs/researches/groups/group-003022-98773c946d3c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-rp1.c`
- Purpose: Raspberry Pi RP1 pinctrl/GPIO/IRQ driver for 54 GPIOs across 3 banks. It combines mux, pad control, GPIO direction/value, legacy DT translation, and IRQ delivery in one driver.
- Important symbols/configuration:
  - Hardware description: `rp1_gpio_fields`, `rp1_inte_fields`, `rp1_rio_fields`, `rp1_pad_fields`, `rp1_iobanks`.
  - Pin/function metadata: `enum funcs`, `rp1_gpio_groups[]`, `rp1_func_names[]`, `rp1_gpio_pin_funcs[]`, and `legacy_fsel_map`.
  - Per-pin state: `struct rp1_pin_info` stores bank/offset plus per-register `regmap_field *` handles.
  - Core pin ops: `rp1_get_fsel()/rp1_set_fsel()`, `rp1_get_dir()/rp1_set_dir()`, `rp1_get_value()/rp1_set_value()`.
  - IRQ path: `rp1_gpio_irq_handler`, `rp1_irq_set_type`, `rp1_gpio_irq_chip`.
  - DT mapping: `rp1_pctl_dt_node_to_map()` supports both generic bindings and Broadcom-style legacy `brcm,pins`/`brcm,function`/`brcm,pull`.
- Dependencies/integration:
  - Uses three MMIO resources and wraps them with three regmaps: GPIO control, RIO, and pads.
  - Integrates with gpiolib IRQ domains using one gpiochip that spans all banks.
  - Exposes both pinctrl generic bindings and backward-compatible Broadcom/Raspberry Pi bindings.
- Integration role:
  - Acts as the RP1 top-level GPIO mux/pad controller for firmware-described boards.
  - `rp1_gen_regfield()` precomputes per-pin register-field handles, so later GPIO/pinconf operations are simple field reads/writes.
- Risks / caveats visible here:
  - `rp1_gpio_irq_handler()` uses `rp1_get_pin(chip, bit_pos)` even for banks 1/2; it should likely offset by `bank->min_gpio`, otherwise IRQ handling for higher banks looks wrong.
  - The loop in `rp1_gpio_irq_handler()` scans 32 bits regardless of actual bank width; without the missing offset fix, mapping correctness is especially fragile.
  - `RP1_ALL_LEGACY_PINS` contains `"gpio22", "gpio32", "gpio24"`; `"gpio32"` in that position looks suspicious.
  - `RP1_FNC(dpi, ...)` includes `"dpi_18bit, dpi_18bit_cpadhi"` as one string literal, which appears to merge two group names accidentally.
  - `rp1_pctl_dt_node_to_map()` uses `rp1_gpio_groups[pin].name` for generic `function` handling in the legacy path; that assumes pin index and group index align, which is not generally true.
  - Global static `rp1_pinctrl_data` means the driver is effectively singleton-oriented.
- Study notes:
  - The RP1 function model has two layers: raw hardware FSEL values (`0..8`) and semantic `enum funcs`; `rp1_gpio_pin_funcs[]` is the translation table.
  - `persist_gpio_outputs` is a module parameter controlling whether freeing a GPIO leaves output state intact.
  - This file is both modern pinctrl code and a compatibility shim for older Raspberry Pi DT bindings.
