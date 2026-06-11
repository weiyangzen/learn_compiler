# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8192-msdc.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8192-msdc.c`
Purpose: MSDC top clock gate provider for storage controllers and related bridges. Important symbols: one no-setclr-inv bank, gates referencing `aes_msdcfde_sel`, `infra_msdc*`, `axi_sel`, and low-frequency refs. Dependencies/integration: DT compatible `mediatek,mt8192-msdc_top`, simple probe/remove. Risks/study notes: many parents come from infra/top domains, so this block is more of a top-storage glue clock provider than a standalone controller-local gate bank.
