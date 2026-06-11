# Research: sources/bpf-next/drivers/clk/sunxi/clk-a10-mod1.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-a10-mod1.c`
Purpose: legacy “mod1” composite clock: parent mux plus gate, no rate logic beyond parent propagation. Important symbols/config: mux field at bits 16..17, gate at bit 31, up to four DT-supplied parents, `CLK_SET_RATE_PARENT` enabled. Dependencies/integration: OF-only provider built on raw `clk_mux`/`clk_gate` objects. Risks/study notes: this is much narrower than `sunxi-ng` module clock support; it delegates all rate shaping to parents.
