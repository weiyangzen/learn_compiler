# Research: sources/bpf-next/drivers/pinctrl/berlin/berlin.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/berlin/berlin.c`
Purpose: Shared Marvell Berlin pinctrl core that turns static group/function tables into Linux pinctrl state and performs regmap-based mux writes. Important symbols: `struct berlin_pinctrl` stores regmap, descriptor, dynamically built `pinfunction[]`, and pinctrl device; `berlin_pinctrl_dt_node_to_map()` expects DT nodes with `function` and `groups` strings; `berlin_pinctrl_build_state()` deduplicates function names across groups and backfills each function’s supported groups; `berlin_pinmux_set()` finds the per-group muxval and updates register bits via `regmap_update_bits()`. Dependencies/integration: pinctrl core, syscon/regmap, `berlin.h` descriptors, and `pinctrl-utils`. Risks: dynamic function table sizing uses `1 << (bit_width + 1)` as a maximum heuristic, which overallocates but is safe; duplicate function names rely on string equality and first-match traversal; there is no pinconf support, only muxing. Study notes: `berlin_pinctrl_probe()` derives regmap from the parent OF node, while `berlin_pinctrl_probe_regmap()` supports direct-regmap callers like BG4CT/AS370.
