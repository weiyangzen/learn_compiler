# Research: sources/bpf-next/drivers/soc/rockchip/grf.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/rockchip/grf.c`
Purpose: Early initialization of Rockchip General Register Files defaults for multiple SoCs.

Important symbols/configuration: `struct rockchip_grf_value` entries encode register writes, mostly using high-word masked fields via `FIELD_PREP_WM16_CONST`. Per-SoC `rockchip_grf_info` tables describe fixes like disabling auto JTAG switching, selecting PWM muxing, or forcing USB3 OTG mode bits. `rockchip_grf_init()` iterates all matching available nodes, gets their syscon regmap, and writes each default.

Dependencies/integration: Syscon regmap access, DT-compatible matching, postcore init ordering.

Risks/study notes: These are unconditional writes on every matching node; they assume firmware either left defaults or that Linux-owned defaults are always preferable. Errors are logged but do not abort boot.
