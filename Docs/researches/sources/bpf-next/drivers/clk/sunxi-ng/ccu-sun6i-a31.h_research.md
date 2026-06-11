# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-a31.h

Source group: `group-001188-517dbc1b34b4`
Grouped report: `Docs/researches/groups/group-001188-517dbc1b34b4_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun6i-a31.h`
- Purpose: local clock ID header tying this CCU driver to DT binding clock/reset numbers.
- Important symbols/configuration: numeric `CLK_*` indices for `sun6i_a31_hw_clks`, with comments marking clocks exported directly by bindings versus internal-only slots; `CLK_NUMBER` derives from `CLK_OUT_C + 1`.
- Dependencies: includes DT binding headers `sun6i-a31-ccu.h` and reset bindings.
- Integration role: keeps the `.hws[]` array layout in `ccu-sun6i-a31.c` aligned with external consumers.
- Risks: gaps and “exported” comment markers mean index stability matters; wrong ordering would silently corrupt the clock provider ABI.
- Study notes: comments are part of the contract, especially around omitted/internal clocks like generated 2x outputs or unimplemented EMAC.
