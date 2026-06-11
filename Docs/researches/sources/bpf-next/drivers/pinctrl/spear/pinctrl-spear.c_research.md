# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear.c`
- Purpose: generic SPEAr pinmux core that applies SoC-specific mux tables and optionally configures platform pinmux modes.
- Important symbols: `muxregs_endisable`, `set_mode`, `pmx_init_addr`, `pmx_init_gpio_pingroup_addr`, `spear_pinctrl_ops`, `spear_pinmux_ops`, `spear_pinctrl_probe`.
- Dependencies: consumes machine data structures from `pinctrl-spear.h`, uses regmap-backed register access, and generic pinctrl/pinmux core APIs.
- Integration role: provides the reusable runtime for individual SPEAr SoC files to register groups, functions, modemux tables, GPIO pin groups, and optional global mode registers.
- DT behavior: child nodes specify `st,function` plus string list `st,pins`; the core emits only mux-group maps, with no generic pinconf handling.
- GPIO integration: `gpio_request_enable` and `gpio_disable_free` can toggle extra mux registers for GPIO-capable groups, plus optional machine-specific callbacks.
- Risks: `spear_pinctrl_endisable()` ignores the `function` argument and only uses group/mode data; this is valid if group metadata is authoritative but makes function/group mismatches invisible here.
- Study notes: the model is older than the Sophgo/SpacemiT drivers: everything is predefined in C tables and DT only picks among named groups/functions.
