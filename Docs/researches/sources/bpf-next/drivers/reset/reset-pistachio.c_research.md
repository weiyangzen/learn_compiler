# Research: sources/bpf-next/drivers/reset/reset-pistachio.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-pistachio.c`
Purpose: Pistachio peripheral reset controller with sparse logical-to-hardware bit remapping.

Important symbols/configuration: `pistachio_reset_shift()` is the core translation logic, mapping contiguous DT IDs onto discontinuous hardware bit positions; assert/deassert are simple masked `regmap_update_bits()` calls on `PISTACHIO_SOFT_RESET`.

Dependencies/integration: Uses the parent syscon regmap and exposes `PISTACHIO_RESET_MAX + 1` resets.

Risks/study notes: Unsupported IDs return `-EINVAL` from the shift helper. The sparse mapping means the dt-binding numbering is not identical to hardware bit numbering.
