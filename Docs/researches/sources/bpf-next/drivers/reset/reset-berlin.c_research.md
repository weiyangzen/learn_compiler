# Research: sources/bpf-next/drivers/reset/reset-berlin.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-berlin.c`
Purpose: Marvell/Synaptics Berlin reset controller with encoded `(offset, bit)` reset IDs.

Important symbols/configuration: `berlin_reset_xlate()` builds IDs as `(offset << 8) | bit` with `bit < 32`; `.reset` writes the bit mask to the target register and waits `udelay(10)` for effect.

Dependencies/integration: Fetches a parent syscon regmap from the device-tree parent node; provider is registered via plain `reset_controller_register()`.

Risks/study notes: Only reset pulse is supported, not persistent assert/deassert or status. Consumer DT data must supply two cells with the register offset and bit number.
