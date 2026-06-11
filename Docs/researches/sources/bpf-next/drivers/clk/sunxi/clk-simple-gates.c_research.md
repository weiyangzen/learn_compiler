# Research: sources/bpf-next/drivers/clk/sunxi/clk-simple-gates.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-simple-gates.c`
Purpose: generic legacy provider for large banks of simple gate clocks described by `clock-indices`. Important symbols/config: iterates over DT `clock-indices`, maps index to register/bit, registers onecell gate clocks, and optionally pre-enables “protected” critical gates for specific compatibles. Dependencies/integration: used by many old bus-gate providers listed through `CLK_OF_DECLARE`. Risks/study notes: critical clocks are hardcoded by numeric index, so binding/index drift would be dangerous.
