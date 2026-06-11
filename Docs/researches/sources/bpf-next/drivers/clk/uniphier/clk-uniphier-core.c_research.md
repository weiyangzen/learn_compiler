# Research: sources/bpf-next/drivers/clk/uniphier/clk-uniphier-core.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier-core.c`
Purpose: main UniPhier clock platform driver and registration dispatcher. `uniphier_clk_register()` switches on `uniphier_clk_data.type` and calls a type-specific constructor; `uniphier_clk_probe()` fetches the parent syscon `regmap`, sizes a `clk_hw_onecell_data` array from the maximum `idx`, registers all described clocks, and exposes an OF hw provider. Integration role: this is the runtime engine that consumes the static data arrays from `clk-uniphier-sys.c`, `-mio.c`, and `-peri.c`. Dependencies are `syscon_node_to_regmap()`, platform OF match data, and type-specific registration helpers. Risks/study notes: failed individual clock registrations are warned and skipped, so one bad entry does not abort the provider; `idx == -1` clocks exist only as internal parents and are intentionally absent from the exported onecell index map.
