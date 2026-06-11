# Research: sources/bpf-next/drivers/pinctrl/pinctrl-rockchip.h

Source group: `group-003022-98773c946d3c`
Grouped report: `Docs/researches/groups/group-003022-98773c946d3c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-rockchip.h`
- Purpose: shared internal header for Rockchip pinctrl/gpio drivers. It defines the pin numbering scheme, SoC type enums, bank/controller metadata, and pin group/function/config structures consumed by `pinctrl-rockchip.c` and related Rockchip GPIO code.
- Important symbols:
  - Global pin number macros `RK_GPIO0_A0` through `RK_GPIO4_D7`.
  - `enum rockchip_pinctrl_type`: identifies SoC families and gates special-case logic.
  - `struct rockchip_pin_bank`: main per-bank object; includes GPIO resources, iomux/drive/pull descriptors, deferred pinconf list, route/recalc masks, and gpiochip state.
  - `struct rockchip_pin_ctrl`: per-SoC static description including bank array, mux offsets, route/recalc tables, and register-calculation callbacks.
  - `struct rockchip_iomux`, `struct rockchip_drv`, `enum rockchip_pin_drv_type`, `enum rockchip_pin_pull_type`.
  - `struct rockchip_mux_recalced_data` and `struct rockchip_mux_route_data`: encode hardware exceptions that do not fit linear register formulas.
  - `struct rockchip_pin_group`, `struct rockchip_pmx_func`, `struct rockchip_pin_deferred`.
- Dependencies/integration:
  - Pulls in kernel `gpio_chip`, `irq_domain`, `regmap`, `clk`, `pinctrl_gpio_range`, and `pin_config_param` abstractions.
  - Serves as the ABI between the generic Rockchip pinctrl logic and per-SoC static tables.
- Integration role:
  - Makes the C file table-driven: most SoC differences are expressible by filling these structs rather than writing separate drivers.
  - The deferred pinconf mechanism in `rockchip_pin_bank` is important for ordering between pinctrl and child GPIO-bank probe.
- Risks / caveats visible here:
  - `u8` storage for `bank_num`, `nr_pins`, and some route fields is compact but assumes small bank counts and pin ranges.
  - Comments on `struct rockchip_mux_route_data` appear mismatched to field meanings; readers should trust field names and usage in `.c` over the docblock text.
  - The header exposes many mutable pointers (`char *name`, table pointers) even for mostly static data, so misuse elsewhere could corrupt shared SoC descriptions.
- Study notes:
  - Read this header first when navigating `pinctrl-rockchip.c`; it explains almost every table shape used there.
  - `pull_type[4]` and `drv[4]` are per-8-pin-slice descriptors, matching the common Rockchip bank subdivision model.
