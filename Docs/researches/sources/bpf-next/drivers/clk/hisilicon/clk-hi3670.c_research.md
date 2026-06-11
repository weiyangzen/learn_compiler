# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hi3670.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi3670.c`
Purpose: Hi3670 SoC clock controller driver that declaratively describes multiple clock domains (`crgctrl`, `pctrl`, `pmuctrl`, `sctrl`, `iomcu`, `media1`, `media2`) and binds each DT compatible to an init routine. Important symbols are the large `hisi_*_clock` descriptor arrays, the parent-name tables for muxes, and `hi3670_clk_match_table`/`hi3670_clk_probe`.
Dependencies/integration: relies on `dt-bindings/clock/hi3670-clock.h`, common clock framework, OF matching, and helper registrars from local `clk.c`/`clk.h`. The integration model is pure data-driven registration: `hisi_clk_init()` allocates a onecell provider and each init routine registers fixed-rate, gate, mux, factor, and divider clocks in domain-local namespaces.
Risks/study notes: this file is mostly topology and register encoding, so correctness depends on exact IDs, parent names, register offsets, bit positions, and HIWORD-mask usage. Some clocks reuse identical gate bits for clock/pclk pairs, and many mux tables contain `"clk_invalid"` placeholders; those are intentional but make parent-index mistakes easy and worth cross-checking against hardware docs/DT consumers.
