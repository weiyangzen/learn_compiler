# Research: sources/bpf-next/drivers/power/reset/mt6323-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/mt6323-poweroff.c`
Purpose: poweroff via MediaTek PMIC RTC BBPU logic.

Important symbols/config: handler writes `RTC_BBPU_KEY`, triggers `RTC_WRTGR_MT6323`, then polls `RTC_BBPU_CBUSY` clear with `regmap_read_poll_timeout()`, delays 1s, and warns if still alive.

Dependencies/integration: parent `mt6397_chip->regmap`, MMIO resource supplying register base offset, and SYS_OFF poweroff registration.

Risks/study notes: only supports poweroff; individual `regmap_write()` calls before the poll are unchecked.
