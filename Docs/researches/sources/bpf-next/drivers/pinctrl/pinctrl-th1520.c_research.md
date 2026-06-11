# Research: sources/bpf-next/drivers/pinctrl/pinctrl-th1520.c

Source group: `group-003023-2755f1fcc60e`
Grouped report: `Docs/researches/groups/group-003023-2755f1fcc60e_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-th1520.c`
- T-Head TH1520 SoC pinctrl driver with three pad groups, per-pin mux groups, generic pinconf support, and dynamic function creation from DT subnodes.
- The pin tables use `TH1520_PAD(...)` to encode six possible mux types plus a `TH1520_PAD_NO_PADCFG` flag inside `drv_data`; helper accessors (`th1520_pad_muxdata()`, `th1520_pad_no_padcfg()`) decode that metadata at runtime.
- Hardware programming splits into pad config registers (`PADCFG`, 2 pins per 32-bit word) and mux config registers (`MUXCFG`, 8 pins per word). `th1520_padcfg_rmw()` and `th1520_pinmux_set()` serialize MMIO updates with a raw spinlock.
- DT integration is more dynamic than usual: `thead,pad-group` selects one of the three static pin arrays at probe time, and `th1520_pinctrl_dt_node_to_map()` walks child nodes, parses generic pinconf properties plus `function`/`pins`, and registers pinmux functions on the fly with `pinmux_generic_add_function()`.
- Pinconf covers bias disable/pull-up/pull-down, drive strength, input enable, schmitt enable, and slew rate; muxing is strictly per-pin, and each pin is also exposed as its own pinctrl “group”.
- Risks/study notes: any nonzero pull-up argument other than the special strong-pull value is accepted as the weak pull-up case; runtime-added functions are keyed to DT node names and rely on the mutex for serialization but not obvious deduplication; the companion GPIO controller is not in this file, so GPIO integration is limited to the pinmux callbacks.
