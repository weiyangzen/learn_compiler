# Research: sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wmt.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/pinctrl/vt8500/pinctrl-wmt.c`
Wondermedia pinctrl/gpio driver core: it exposes three mux states (`gpio_in`, `gpio_out`, `alt`), parses DT properties `wm,pins`/`wm,function`/`wm,pull`, implements pull bias writes via bank register tables, and registers both `pinctrl_dev` and `gpio_chip`. Important symbols are `wmt_set_pinmux()`, `wmt_pctl_dt_node_to_map()`, `wmt_pinconf_set()`, and `wmt_pinctrl_probe()`. It depends on bank metadata from `struct wmt_pinctrl_data` and Linux pinctrl/gpio/of APIs; integration is “one group per pin” with group names supplied externally. Risks/study notes: `wmt_desc` is a mutable file-global descriptor rewritten at probe time, so multiple instances would share state; `pin_config_get` is unsupported; group lookup is linear; DT parsing validates bank range but still relies on external pin/group tables being consistent.
