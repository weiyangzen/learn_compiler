# Research: sources/bpf-next/drivers/pinctrl/pinctrl-ingenic.c

Source group: `group-003019-b02bb18d911c`
Grouped report: `Docs/researches/groups/group-003019-b02bb18d911c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-ingenic.c`
- Purpose: unified Ingenic pinctrl+pinmux+pinconf+GPIO+GPIO-IRQ driver spanning many SoC generations (`JZ4730` through `X2100`). Most of the file is static SoC description data; the reusable logic is in the lower half.
- Important symbols/config:
  - `enum jz_version`, `enabled_socs`, `is_soc_or_above()` gate nearly every register-path decision.
  - `struct ingenic_chip_info` is the per-SoC ABI/config hub: bank count, register stride, version, group/function tables, pull-up/down capability bitmaps, optional `regmap_access_table`.
  - `INGENIC_PIN_GROUP*` and `INGENIC_PIN_FUNCTION` macros build the pinctrl generic tables. `group_desc.data` is overloaded: either a small integer mux mode (`0..3`) or a per-pin mode array.
  - Register families differ by generation: old JZ4730 paired 2-bit function/IRQ encodings, JZ4740/JZ4770 set/clear style GPIO blocks, X1000+ shadow programming (`REG_PZ_BASE`, `REG_PZ_GID2LD`), X1830/X2000 richer bias/slew/Schmitt controls.
- Dependencies/integration:
  - Relies on Linux generic pinctrl/pinmux/pinconf helpers (`pinctrl_generic_*`, `pinmux_generic_*`, `pinconf_generic_*`), `regmap`, GPIO core, IRQ core, OF child nodes, and platform resources.
  - `ingenic_pinctrl_probe()` builds the regmap, registers all groups/functions, then walks child GPIO nodes and instantiates one `gpio_chip`+IRQ domain per bank via `ingenic_gpio_probe()`.
  - OF matching is split between parent pinctrl compatibles (`ingenic_pinctrl_of_matches`) and child bank compatibles (`ingenic_gpio_of_matches`).
- Core behavior:
  - Pin muxing: `ingenic_pinmux_set_pin_fn()` and `ingenic_pinmux_set_mux()` translate generic function/group selections into register writes, with heavy SoC-specific branching.
  - GPIO direction/value/IRQ: `ingenic_gpio_set_value()`, `irq_set_type()`, `ingenic_gpio_irq_*()`, and chained handler `ingenic_gpio_irq_handler()` expose each bank as a GPIO controller with per-pin IRQs.
  - Pin config: `ingenic_pinconf_get()/set()` support bias, output level, and on newer SoCs Schmitt and slew rate.
- Risks / notable visible issues:
  - `jzpc->gc` is overwritten for each child GPIO bank in `ingenic_gpio_probe()`. Later `PIN_CONFIG_LEVEL` uses `jzpc->gc` to compute `pin - jzpc->gc->base`; that only works for the last probed bank and can misaddress pins from earlier banks.
  - `x2000_pwm3_groups[] = { "pwm3-c", "pwm3-r", };` references `"pwm3-r"` but the defined group is `"pwm3-e"`. This looks like a concrete group-name typo in function wiring.
  - `x1600_lcd_groups[]` includes `"lcd-no-pins"`, but no such group is defined in `x1600_groups`.
  - The SoC tables are copy-paste heavy; visible examples like `x2000_mmc0_4bit_pins[] = { 0x74, 0x75, 0x75 }` deserve audit because table correctness directly defines mux ABI.
- Study notes:
  - Read this as two layers: large declarative SoC data tables first, then a compact cross-generation state machine below.
  - The hardest part is register evolution across generations; following `is_soc_or_above()` branches is more useful than scanning every pin list.
