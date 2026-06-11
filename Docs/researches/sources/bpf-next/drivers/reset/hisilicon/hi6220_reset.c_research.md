# Research: sources/bpf-next/drivers/reset/hisilicon/hi6220_reset.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/hisilicon/hi6220_reset.c`
Purpose: Reset controller for Hi6220 sysctrl/mediactrl/aoctrl domains.

Important symbols/configuration: Three controller types (`PERIPHERAL`, `MEDIA`, `AO`) select different register layouts and op tables; peripheral IDs encode bank in the high byte and bit in the low byte; AO assert/deassert sequences additionally manage isolation and clock gating.

Dependencies/integration: Platform driver matched by three compatibles; regmap comes from `syscon_node_to_regmap(np)` and the provider uses plain `reset_controller_register()` rather than devm.

Risks/study notes: `PERIPH_MAX_INDEX` is `0x509`, so `nr_resets` is not “count of actual lines” so much as “maximum encodable ID”; consumer IDs must match the bank/bit encoding. The AO deassert ordering explicitly preserves vendor behavior over a potentially safer sequence.
