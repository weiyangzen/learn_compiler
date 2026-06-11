# Research: sources/bpf-next/drivers/reset/reset-aspeed.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-aspeed.c`
Purpose: AST2700 reset controller driver exposed as auxiliary devices, split across two reset domains.

Important symbols/configuration: `ast2700_reset0_signals[]` and `ast2700_reset1_signals[]` are large per-reset tables containing register offset, bit mask, and whether the block has dedicated set/clear registers; `aspeed_reset_assert/deassert/status()` use either direct set/clear writes or locked read-modify-write.

Dependencies/integration: Auxiliary driver keyed by names like `clk_ast2700.reset0`; base MMIO address is passed in `platform_data`; OF node is inherited from the parent.

Risks/study notes: The `driver_data` pointer is cast away from `const`, but treated read-only. Dedicated-clear versus RMW paths are mixed in the same table, so correctness depends entirely on the per-signal metadata.
