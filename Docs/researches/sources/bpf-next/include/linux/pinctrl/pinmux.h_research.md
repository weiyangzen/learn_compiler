# Research: sources/bpf-next/include/linux/pinctrl/pinmux.h

Source group: `group-003799-402119aa2ed6`
Grouped report: `Docs/researches/groups/group-003799-402119aa2ed6_research.md`

## `sources/bpf-next/include/linux/pinctrl/pinmux.h`
Defines the `struct pinmux_ops` contract for mux-capable pin controllers. Key hooks cover reservation, function enumeration, mux selection, GPIO handoff, and the `strict` policy bit controlling simultaneous GPIO/mux ownership. Integration risk is ownership semantics: drivers must align `function_is_gpio`, `gpio_request_enable`, and `strict` with actual hardware capabilities or the core’s collision checks become incorrect.
