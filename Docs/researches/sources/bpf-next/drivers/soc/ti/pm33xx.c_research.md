# Research: sources/bpf-next/drivers/soc/ti/pm33xx.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/pm33xx.c`
- Purpose: AM33xx/AM43xx suspend and low-power orchestration, including SRAM-resident idle code, EMIF self-refresh support, RTC scratch usage, wakeup M3 coordination, and system suspend hooks.
- Important symbols: `am33xx_push_sram_idle()`, `am33xx_do_sram_idle()`, `am33xx_pm_suspend()`, `am33xx_pm_begin()/end()`, `am33xx_pm_alloc_sram()`, `am33xx_pm_rtc_setup()`, `am33xx_pm_probe()`.
- Dependencies/integration: consumes platform PM ops (`struct am33xx_pm_platform_data`), SRAM pools from DT, RTC/nvmem scratch cells, EMIF SRAM helper tables, wakeup M3 IPC, runtime PM, and system suspend core hooks.
- Risks: heavy use of global state and hardcoded platform assumptions; RTC-only/off-mode paths require multiple subsystems to be present and synchronized; failure handling is intricate and suspend-specific behavior depends on wakeup M3 firmware responses.
- Study notes: the core pattern is “copy tiny suspend/resume code and data into SRAM, tell wakeup M3 where resume code lives, then enter low power with different flag combinations.”
