# Research: sources/bpf-next/drivers/watchdog/pm8916_wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/pm8916_wdt.c`
Qualcomm PM8916 PMIC watchdog as a child of the PON block, using a regmap inherited from the PMIC MFD and a base address read from the parent’s `reg` property. Important state is the split S1/S2 timer model (`RESET_S1_TIMER`, `RESET_S2_TIMER`), optional bark IRQ support for pretimeout, and bootstatus synthesis from `POFF_REASON1/2`. Risk: `pm8916_wdt_configure_timers()` writes `timeout - pretimeout` with no explicit validation that pretimeout is not larger than timeout.
