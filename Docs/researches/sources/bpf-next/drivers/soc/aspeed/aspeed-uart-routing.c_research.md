# Research: sources/bpf-next/drivers/soc/aspeed/aspeed-uart-routing.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/aspeed/aspeed-uart-routing.c`
- Purpose: sysfs-based runtime routing control for ASPEED UART/IO mux selections.
- Important symbols: `struct aspeed_uart_routing_selector`, per-SoC selector tables, generic show/store handlers operating on `HICR9`/`HICRA` bitfields, and attribute groups for AST2500 vs AST2600.
- Dependencies/config: parent syscon regmap, platform/of matching, sysfs attribute group creation.
- Integration role: simple admin/debug interface for switching UART source/destination routing without a dedicated char device.
- Risks: writes go straight to mux registers from sysfs; invalid string matching returns `-EINVAL`; no locking beyond regmap serialization.
- Study notes: the per-selector `options[]` arrays are the authoritative mapping between human-readable route names and encoded mux values.
