# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sunxi-dt.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sunxi-dt.c`
Purpose: generic constructor for sunxi pin tables from DT rather than handwritten SoC pin arrays. The main pipeline is `sunxi_pinctrl_dt_read_pinmux()` (reads `allwinner,pinmux`, reusing the last entry when the list is shorter than the pin list), `init_pins_table()` (allocates `sunxi_desc_pin` objects and generated names like `PA0`), `prepare_function_table()` (preallocates per-pin function arrays, seeds `gpio_in`, `gpio_out`, optional `irq`, and temporarily uses `variant` as a function-count scratch field), `fill_pin_function()` (adds DT-defined functions and warns on missing pins/invalid mux/conflicts), and `sunxi_pinctrl_dt_table_init()` (orchestrates then calls `sunxi_pinctrl_init_with_flags()`). Dependencies are the OF/property APIs, managed allocation, and the generic sunxi pinctrl ABI in `pinctrl-sunxi.h`. Main risks are DT correctness and statefulness: function lookup is linear, duplicate/conflicting definitions are only warned, and `desc->npins` is incremented during table construction, so callers must treat the descriptor as one-shot initialization state rather than reusable immutable metadata.
