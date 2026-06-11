# Research: sources/bpf-next/drivers/rtc/rtc-ds2404.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ds2404.c`
Purpose: GPIO-bitbanged RTC driver for the DS2404, implementing scratchpad/memory transactions in software. Important symbols: `ds2404_reset()`, `ds2404_{read,write}_byte()`, `ds2404_{read,write}_memory()`, and `ds2404_enable_osc()` which writes control register `0x201`. Dependencies/integration: GPIO descriptor API, microsecond delays, RTC core, platform device binding. Risks/study notes: protocol loops are fully synchronous with no locking or timeout on the final `while (gpiod_get_value(chip->dq_gpiod))`; timing is hard-coded via `udelay()`, so latency-sensitive GPIO backends could be fragile; no alarm/NVRAM abstraction is exposed despite general memory access helpers.
