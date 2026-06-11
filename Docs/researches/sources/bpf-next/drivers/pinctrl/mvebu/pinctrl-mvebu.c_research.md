# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-mvebu.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-mvebu.c`
- Purpose: common MVEBU pinctrl core implementing pinctrl, pinmux, pinconf, DT translation, GPIO-range hookup, and generic MMIO/regmap control backends.
- Important symbols: internal objects `mvebu_pinctrl`, `mvebu_pinctrl_group`, `mvebu_pinctrl_function`; backend helpers `mvebu_mmio_mpp_ctrl_get/set()` and `mvebu_regmap_mpp_ctrl_get/set()`; registration entry points `mvebu_pinctrl_probe()`, `mvebu_pinctrl_simple_mmio_probe()`, `mvebu_pinctrl_simple_regmap_probe()`.
- Dependencies/config: uses Linux pinctrl/pinmux/pinconf frameworks, DT properties `marvell,function` and `marvell,pins`, gpio range registration through `pinctrl_add_gpio_range()`, and either raw MMIO or syscon/regmap access supplied by SoC front-ends.
- Integration role: all MVEBU front-end files reduce to building `struct mvebu_pinctrl_soc_info`; this file turns that declarative data into groups, functions, settings, and runtime ops.
- Risks: `mvebu_pinctrl_dt_node_to_map()` increments `n` only for valid pins/groups but stores `*num_maps = nmaps`, so invalid entries can leave unused map slots counted as valid; `mvebu_pinmux_set()` error logging uses `func->groups[gid]` even though `gid` is a global group index, not necessarily an index into that function’s group array; several helpers mutate settings flags in-place, so front-end mode tables are not immutable after probe.
- Study notes: the key mental model is “controls define muxable units; modes attach settings to pins/groups; functions are synthesized by scanning settings.” The unnamed-control path is especially important: one control range becomes per-pin groups named `mpp%d`.
