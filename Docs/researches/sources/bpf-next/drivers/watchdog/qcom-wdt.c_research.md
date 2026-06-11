# Research: sources/bpf-next/drivers/watchdog/qcom-wdt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/qcom-wdt.c`
Qualcomm watchdog-core driver for multiple register layouts (`apcs_tmr`, `kpss`) with optional bark IRQ pretimeout support and restart support that forces a fast bite. Important symbols are the layout tables, `struct qcom_wdt_match_data`, `qcom_wdt_start()` programming bark/bite ticks from the clock rate, and `cpu-offset` DT handling to select CPU0’s timer block. Main risk is lack of validation for `pretimeout <= timeout`: `bark = timeout - pretimeout` can underflow and program a huge bark interval.
