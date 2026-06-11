# Research: sources/bpf-next/drivers/pinctrl/pinctrl-stmfx.c

Source group: `group-003023-2755f1fcc60e`
Grouped report: `Docs/researches/groups/group-003023-2755f1fcc60e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-stmfx.c`
- Pinctrl/GPIO/IRQ subdriver for the STMFX multi-function expander, exposed as a platform child of the STMFX MFD; it mainly offers GPIO-style pinconf rather than mux groups.
- `struct stmfx_pinctrl` holds the MFD handle, pinctrl/gpiochip state, IRQ register caches (`irq_gpi_src/type/evt/toggle_edge`), a valid-pin mask derived from `gpio-ranges`, and PM register backups.
- Pinctrl integration is intentionally minimal: there are no real groups/functions (`get_groups_count()` returns `0`), and DT mapping is delegated to `pinconf_generic_dt_node_to_map_pin`; per-pin config is implemented through `stmfx_pinconf_get/set()` using GPIO direction, type, and PUPD registers.
- GPIO/IRQ integration is stronger: `gpio_chip` is registered for all 24 pins, `stmfx_pinctrl_gpio_function_enable()` enables GPIO/ALTGPIO hardware functions based on available `gpio-ranges`, and a threaded parent IRQ reads `IRQ_GPI_PENDING`, dispatches nested IRQs, and reprograms both-edge triggers.
- Suspend/resume backs up and restores GPIO state/type/dir/PUPD and the IRQ programming arrays, which matters because the expander sits behind regmap/I/O and cannot rely on retained state.
- Risks/study notes: the both-edge bookkeeping looks fragile in visible code (`irq_toggle_edge` clearing and `irq_gpi_type` updates use `&= mask`-style operations that deserve scrutiny); availability is strictly gated by `gpio-ranges`, so “pin exists” and “pin usable” are different concepts here.
