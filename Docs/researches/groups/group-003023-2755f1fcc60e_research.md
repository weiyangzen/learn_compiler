## `sources/bpf-next/drivers/pinctrl/pinctrl-single.c`
- Generic DT-driven pinctrl/pinmux driver for “one register per pin” controllers, with optional packed `bit-per-mux`, optional pinconf support, optional wake/IRQ support, and optional suspend context save/restore.
- Core state is in `struct pcs_device`: mapped register window, width-dependent `read`/`write` callbacks, mux mask/shift metadata, pin table, GPIO-function ranges, IRQ domain/chip, and feature flags (`PCS_FEAT_PINCONF`, `PCS_FEAT_IRQ`, `PCS_CONTEXT_LOSS_OFF`, shared-IRQ quirk).
- DT integration is centered on `pcs_dt_node_to_map()`, which parses either `pinctrl-single,pins` or `pinctrl-single,bits`; `pcs_parse_pinconf()` additionally recognizes vendor pinconf properties like `pinctrl-single,drive-strength`, `...bias-pullup`, `...input-schmitt-enable`.
- Registration path: `pcs_probe()` reads `pinctrl-single,register-width`, optional `...function-mask`, `...function-off`, `...bit-per-mux`, allocates a synthetic pin table, registers with the generic pinctrl/pinmux helpers, then enables optional GPIO-range and IRQ handling.
- IRQ integration is data-driven by `pcs_soc_data` and `pcs_of_match[]`; the driver can either chain a dedicated parent IRQ or share one IRQ across instances, using an `irq_domain` whose hwirq is the register offset.
- Risks/study notes: register access is only wired for 8/16/32-bit widths in `probe()` even though suspend helpers contain 64-bit cases; several direct register updates (`pcs_request_gpio()`, pinconf paths) are not lock-protected like `pcs_set_mux()` is; the legacy `#pinctrl-cells` quirk mutates the OF node at runtime and is compatibility glue, not a clean long-term model.

## `sources/bpf-next/drivers/pinctrl/pinctrl-st.c`
- STMicroelectronics SoC pinctrl/GPIO driver for banked PIO blocks, combining muxing, per-pin packed pinconf state, optional retime programming, gpiochip registration, and GPIO IRQ handling.
- Main abstractions are `struct st_pinctrl`, per-bank `struct st_gpio_bank`, and `struct st_pio_control`; SoC-specific layout comes from `struct st_pctl_data` (`rt_style`, delay tables, and syscfg register offsets for `alt/oe/pu/od/rt`).
- Pin configuration is encoded into a custom opaque `unsigned long` bit layout (`ST_PINCONF_*` macros) carrying OE/PU/OD plus retime fields; retime programming has two hardware styles handled by `st_pinconf_set/get_retime_{packed,dedicated}()`.
- DT parsing is bespoke: controller children that are `gpio-controller` become banks, other children become mux “functions”, and their grandchildren contain `st,pins` properties encoded as `<bank offset mux direction [rt_type rt_delay rt_clk]>`; syscfg access goes through a shared `regmap` from `st,syscfg`.
- GPIO IRQ support is notable: hardware only supports level detection, so edge IRQs are emulated in software via `irq_edge_conf`, `REG_PIO_PCOMP`, and `__gpio_irq_handler()` toggling comparison polarity after each observed level.
- Risks/study notes: `st_gpio_get_direction()` uses `unsigned long config` without visible initialization before `st_pinconf_get_direction()` packs bits into it; many `regmap_field_read()` return values are ignored; DT parsing trusts calculated pins and custom packed config values heavily, so this file is easiest to study by following `st_pctl_probe_dt()` -> `st_pctl_parse_functions()` -> `st_pctl_dt_parse_groups()`.

## `sources/bpf-next/drivers/pinctrl/pinctrl-stmfx.c`
- Pinctrl/GPIO/IRQ subdriver for the STMFX multi-function expander, exposed as a platform child of the STMFX MFD; it mainly offers GPIO-style pinconf rather than mux groups.
- `struct stmfx_pinctrl` holds the MFD handle, pinctrl/gpiochip state, IRQ register caches (`irq_gpi_src/type/evt/toggle_edge`), a valid-pin mask derived from `gpio-ranges`, and PM register backups.
- Pinctrl integration is intentionally minimal: there are no real groups/functions (`get_groups_count()` returns `0`), and DT mapping is delegated to `pinconf_generic_dt_node_to_map_pin`; per-pin config is implemented through `stmfx_pinconf_get/set()` using GPIO direction, type, and PUPD registers.
- GPIO/IRQ integration is stronger: `gpio_chip` is registered for all 24 pins, `stmfx_pinctrl_gpio_function_enable()` enables GPIO/ALTGPIO hardware functions based on available `gpio-ranges`, and a threaded parent IRQ reads `IRQ_GPI_PENDING`, dispatches nested IRQs, and reprograms both-edge triggers.
- Suspend/resume backs up and restores GPIO state/type/dir/PUPD and the IRQ programming arrays, which matters because the expander sits behind regmap/I/O and cannot rely on retained state.
- Risks/study notes: the both-edge bookkeeping looks fragile in visible code (`irq_toggle_edge` clearing and `irq_gpi_type` updates use `&= mask`-style operations that deserve scrutiny); availability is strictly gated by `gpio-ranges`, so “pin exists” and “pin usable” are different concepts here.

## `sources/bpf-next/drivers/pinctrl/pinctrl-sx150x.c`
- Regmap-backed pinctrl/GPIO/IRQ driver for Semtech SX1501/2/3/4/5/6/7/8/9 I2C expanders; device behavior is almost entirely table-driven via `struct sx150x_device_data`.
- The per-chip data tables encode GPIO count, register addresses for pullup/pulldown/data/direction/IRQ sense/source, model family (`SX150X_123`, `456`, `789`), and pin descriptors; `SX150X_789` chips additionally expose an `oscio` pin with special handling.
- A custom regmap backend (`sx150x_regmap_reg_read/write()`) normalizes wildly different register widths/layouts into a logical 32-bit view, including `sx150x_maybe_swizzle()` for the awkward 16-pin `RegSense` byte ordering on SX1503/SX1506.
- Integration path: `sx150x_probe()` checks SMBus capabilities, builds the synthetic regmap, initializes hardware (`probe-reset`, misc/autoclear config, “normal mode”), registers pinctrl with generic pinconf DT mapping, adds gpiochip support, then optional threaded nested IRQ handling.
- GPIO/pinconf are tightly coupled: pinconf setters may call `sx150x_gpio_direction_output()`, and OSCIO is treated as output-only clock-level control rather than a normal GPIO line.
- Risks/study notes: `sx150x_pinconf_get()` visibly mishandles pull-up/pull-down reads because it tests `if (!ret)` after successful `regmap_read()`; pull-up/down setters do not clear the opposite bias bit in the same switch arm; the custom regmap layer is the key code path to understand before touching IRQ or pinconf logic.

## `sources/bpf-next/drivers/pinctrl/pinctrl-tb10x.c`
- Pinmux-focused driver for Abilis TB10x, with a large static pin inventory and static pin-group definitions describing which pins share a port/mode and whether that mode is “GPIO-only”.
- The central model is `struct tb10x_pinfuncgrp` plus runtime `struct tb10x_pinctrl`: ports 0..8 map onto 2-bit mode fields in one hardware register, `ports[]` tracks the current mode and a reference count, and `gpios` is a bitmap used to block muxing conflicts.
- DT mapping is simple: each child node names an `abilis,function`, and `tb10x_dt_node_to_map()` creates one mux map binding that function to the child node name as the group selector.
- Mux/GPIO arbitration is the interesting part: `tb10x_gpio_request_enable()` scans all groups to find the port/mode required for GPIO use and rejects pins already occupied by an active mux mode, while `tb10x_pctl_set_mux()` rejects ports locked to a different mode or pins currently reserved as GPIO.
- There is no pinconf or gpiochip here; this driver’s role is to keep the port mode register coherent for consumers elsewhere in the system.
- Risks/study notes: mux state accounting only increments `ports[port].count` and there is no visible symmetric decrement for released mux functions, so mode locks appear monotonic; `set_mux()` keys behavior off `group_selector` only, so the DT/function naming contract matters more than function selector semantics.

## `sources/bpf-next/drivers/pinctrl/pinctrl-th1520.c`
- T-Head TH1520 SoC pinctrl driver with three pad groups, per-pin mux groups, generic pinconf support, and dynamic function creation from DT subnodes.
- The pin tables use `TH1520_PAD(...)` to encode six possible mux types plus a `TH1520_PAD_NO_PADCFG` flag inside `drv_data`; helper accessors (`th1520_pad_muxdata()`, `th1520_pad_no_padcfg()`) decode that metadata at runtime.
- Hardware programming splits into pad config registers (`PADCFG`, 2 pins per 32-bit word) and mux config registers (`MUXCFG`, 8 pins per word). `th1520_padcfg_rmw()` and `th1520_pinmux_set()` serialize MMIO updates with a raw spinlock.
- DT integration is more dynamic than usual: `thead,pad-group` selects one of the three static pin arrays at probe time, and `th1520_pinctrl_dt_node_to_map()` walks child nodes, parses generic pinconf properties plus `function`/`pins`, and registers pinmux functions on the fly with `pinmux_generic_add_function()`.
- Pinconf covers bias disable/pull-up/pull-down, drive strength, input enable, schmitt enable, and slew rate; muxing is strictly per-pin, and each pin is also exposed as its own pinctrl “group”.
- Risks/study notes: any nonzero pull-up argument other than the special strong-pull value is accepted as the weak pull-up case; runtime-added functions are keyed to DT node names and rely on the mutex for serialization but not obvious deduplication; the companion GPIO controller is not in this file, so GPIO integration is limited to the pinmux callbacks.

## `sources/bpf-next/drivers/pinctrl/pinctrl-tps6594.c`
- Combined pinmux/GPIO driver for TI TPS6594-family PMICs (`TPS6594`, `TPS6593`, `LP8764`, `TPS65224`, `TPS652G1`), using pinctrl for mux selection and `gpio-regmap` for GPIO line handling.
- Function exposure is table-driven: each variant has static pin descriptors, per-function group lists, and `struct tps6594_pinctrl_function` entries carrying the hardware mux value; special-case pins are handled through `muxval_remap` tables.
- `struct tps6594_pinctrl` is a lightweight template-instantiated descriptor containing variant-specific function tables, pin count, GPIO mux mask, and remap table; `probe()` selects the right template based on `tps->chip_id`.
- Pinctrl groups are single pins, DT mapping is delegated to `pinconf_generic_dt_node_to_map_group`, and `tps6594_pmx_set_mux()` writes the mux selector bits in `TPS6594_REG_GPIOX_CONF(pin)` after applying any special remap.
- GPIO integration is outsourced to `gpio-regmap`: `tps6594_gpio_regmap_xlate()` translates logical GPIO offsets into PMIC registers for direction/input/output, while pinctrl’s `gpio_set_direction()` only ensures the pin is muxed to GPIO mode.
- Risks/study notes: there is no pinconf implementation here, only mux + GPIO; the probe switch has no visible hard error for unknown `chip_id`; variant-specific remap tables are essential because some pins reuse the same logical function names with different hardware mux values.
