# Research: sources/bpf-next/drivers/reset/reset-uniphier-glue.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-uniphier-glue.c`
- Purpose: UniPhier “glue layer” reset block that depends on enabling a small set of clocks and deasserting named shared resets before exposing a simple active-low MMIO reset controller.
- Key symbols: `uniphier_glue_reset_soc_data` lists required clock/reset names per compatible; probe bulk-enables clocks, bulk-gets shared-deasserted resets, then registers `reset_simple_ops` on its own MMIO block.
- Dependencies/integration: integrates with clock framework, reset framework, and reuse of `reset_simple_data`; variants cover USB3 and AHCI glue blocks across SoCs.
- Risks/study notes: preconditions (clock enable + upstream reset deassert) are part of the contract; the local controller then only manages bits in its resource window.
