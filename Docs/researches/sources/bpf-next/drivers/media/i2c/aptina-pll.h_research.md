# Research: sources/bpf-next/drivers/media/i2c/aptina-pll.h

Source group: `group-002131-43e722e4cbea`
Grouped report: `Docs/researches/groups/group-002131-43e722e4cbea_research.md`

## `sources/bpf-next/drivers/media/i2c/aptina-pll.h`
- Purpose: public API contract for the Aptina PLL helper.
- Important symbols: `struct aptina_pll` carries input clocks plus output `n/m/p1`; `struct aptina_pll_limits` captures ext/internal/output clock and divider/multiplier bounds; `aptina_pll_calculate()` is the exported solver entry point.
- Dependencies/integration: intentionally minimal and sensor-driver-facing; no media types here beyond an opaque `struct device`.
- Study notes: the header makes the helper reusable across multiple Aptina/ON Semi drivers without embedding policy about register programming.
