# Research: sources/bpf-next/drivers/watchdog/mtk_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/mtk_wdt.c`
Full-featured Mediatek watchdog plus reset-controller driver: it handles watchdog start/stop/restart, pretimeout IRQ delivery, SoC-specific reset-controller sizing from DT bindings, and exposes software reset lines through `reset_controller_dev`. Important pieces are `WDT_MODE`, `WDT_LENGTH`, `WDT_SWSYSRST{,_EN}`, the `mtk_wdt_data` SoC table, and `toprgu_reset_*()` spinlock-protected reset control. Risks/study notes: pretimeout is not arbitrary, it is effectively half the timeout; DT booleans `mediatek,disable-extrst` and `mediatek,reset-by-toprgu` are read only after initial watchdog init/register paths; and the file mixes watchdog and reset-controller responsibilities, so review both subsystems together.
