# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-infra_ao.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-infra_ao.c`
Purpose: major always-on infra clock and reset provider for MT8188 peripherals. Important symbols: five gate register banks, many `GATE_INFRA_AO*` macros with critical flags, `infra_ao_rst_desc` using `MTK_RST_SET_CLR`, bank offsets from reset bindings, and sparse `infra_ao_idx_map` remapping public reset IDs to bank/bit positions. Dependencies/integration: DT compatible `mediatek,mt8188-infracfg-ao`, heavy dependence on top-level mux outputs like `top_axi`, `top_pwm`, `top_uart`; generic simple probe/remove. Risks/study notes: this is one of the highest-impact files because many clocks are marked `CLK_IS_CRITICAL`; reset mapping errors would be subtle because only selected indices are explicitly remapped.
