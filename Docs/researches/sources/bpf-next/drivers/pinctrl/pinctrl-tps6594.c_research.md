# Research: sources/bpf-next/drivers/pinctrl/pinctrl-tps6594.c

Source group: `group-003023-2755f1fcc60e`
Grouped report: `Docs/researches/groups/group-003023-2755f1fcc60e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-tps6594.c`
- Combined pinmux/GPIO driver for TI TPS6594-family PMICs (`TPS6594`, `TPS6593`, `LP8764`, `TPS65224`, `TPS652G1`), using pinctrl for mux selection and `gpio-regmap` for GPIO line handling.
- Function exposure is table-driven: each variant has static pin descriptors, per-function group lists, and `struct tps6594_pinctrl_function` entries carrying the hardware mux value; special-case pins are handled through `muxval_remap` tables.
- `struct tps6594_pinctrl` is a lightweight template-instantiated descriptor containing variant-specific function tables, pin count, GPIO mux mask, and remap table; `probe()` selects the right template based on `tps->chip_id`.
- Pinctrl groups are single pins, DT mapping is delegated to `pinconf_generic_dt_node_to_map_group`, and `tps6594_pmx_set_mux()` writes the mux selector bits in `TPS6594_REG_GPIOX_CONF(pin)` after applying any special remap.
- GPIO integration is outsourced to `gpio-regmap`: `tps6594_gpio_regmap_xlate()` translates logical GPIO offsets into PMIC registers for direction/input/output, while pinctrl’s `gpio_set_direction()` only ensures the pin is muxed to GPIO mode.
- Risks/study notes: there is no pinconf implementation here, only mux + GPIO; the probe switch has no visible hard error for unknown `chip_id`; variant-specific remap tables are essential because some pins reuse the same logical function names with different hardware mux values.
