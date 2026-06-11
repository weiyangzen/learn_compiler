# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-lpass-lpi.h

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-lpass-lpi.h`
- Purpose: shared LPASS LPI pinctrl definitions for variant drivers and the generic implementation in `pinctrl-lpass-lpi.c`.
- Important symbols/configuration: defines register offsets/masks (`LPI_GPIO_CFG_REG`, `LPI_GPIO_VALUE_REG`, pull/drive/OE masks), drive-strength conversion macro `LPI_GPIO_DS_TO_VAL(v)`, and construction macros `LPI_FUNCTION`, `LPI_PINGROUP`, `LPI_PINGROUP_OFFSET`. `struct lpi_pingroup`, `struct lpi_function`, and `struct lpi_pinctrl_variant_data` form the variant ABI.
- Dependencies/integration: includes `../core.h` for pinctrl core types and exposes `lpi_pinctrl_probe()` / `lpi_pinctrl_remove()` for variant platform drivers.
- Risks: `LPI_GPIO_DS_TO_VAL(v)` assumes even milliamp values in the supported hardware encoding; bad inputs would silently map poorly. The `LPI_FLAG_SLEW_RATE_SAME_REG` and `LPI_FLAG_USE_PREDEFINED_PIN_OFFSET` flags materially change register addressing semantics, so variant data must set them correctly.
- Study notes: this header is the schema for all LPASS LPI variants. Understanding the macro-generated `funcs[]` ordering is important because `lpi_gpio_set_mux()` selects the mux by linear search over these arrays.
