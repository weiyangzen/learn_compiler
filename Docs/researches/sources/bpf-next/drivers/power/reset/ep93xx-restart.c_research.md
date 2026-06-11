# Research: sources/bpf-next/drivers/power/reset/ep93xx-restart.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/ep93xx-restart.c`
Purpose: EP93xx restart via auxiliary bus wrapper around a syscon/regmap provider.

Important symbols/config: `struct ep93xx_restart` stores `ep93xx_regmap_adev *`; handler sets then clears `EP93XX_SYSCON_DEVCFG_SWRST`; restart is registered with notifier priority 128.

Dependencies/integration: auxiliary device name `soc_ep93xx.reset-ep93xx`, SoC-specific callback table in `ep93xx_regmap_adev`, and restart notifier chain.

Risks/study notes: the actual register access abstraction lives outside this file; if `update_bits` is absent, probe refuses to bind.
