# Research: sources/bpf-next/drivers/reset/reset-a10sr.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-a10sr.c`
Purpose: Reset controller for the Altera Arria10 System Resource chip’s HPS-exposed reset lines.

Important symbols/configuration: `a10sr_reset_shift()` translates logical reset IDs from dt-bindings into sparse hardware bit positions; `a10sr_reset_update()` programs an external regmap with active-low semantics (`assert ? 0 : mask`); status reads the external register bit state.

Dependencies/integration: Child platform driver under an MFD parent exposing `struct altr_a10sr` and `regmap`; controller registered with devm.

Risks/study notes: Unsupported IDs return `-EINVAL` from the translation helper. Hardware mapping is sparse and non-linear, so dt-binding changes must stay synchronized with `a10sr_reset_shift()`.
