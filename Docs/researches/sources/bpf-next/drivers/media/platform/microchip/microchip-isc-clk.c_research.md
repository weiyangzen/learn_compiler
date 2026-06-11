# Research: sources/bpf-next/drivers/media/platform/microchip/microchip-isc-clk.c

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/microchip/microchip-isc-clk.c`
Clock-provider support for ISC internal clocks. It implements `struct clk_ops` for prepare/unprepare/enable/disable/rate-parent selection, backed by ISC registers `ISC_CLKCFG`, `ISC_CLKEN`, `ISC_CLKDIS`, and `ISC_CLKSR`, with runtime PM used to access registers safely. Important symbols are `isc_wait_clk_stable()`, `isc_clk_enable()`, `isc_clk_determine_rate()`, `isc_clk_register()`, and exported init/cleanup helpers `microchip_isc_clk_init()` / `microchip_isc_clk_cleanup()`. Integration role: product drivers call init once they have regmap and `hclock`, exposing `MCK` and optionally `ISPCK` to the rest of the system/DT clock consumers. Risks/study notes: the provider count is capped to 3 parents and `ISC_ISPCK` artificially capped to 2; failures in PM or stability polling directly affect clock registration/use, so suspend/resume and parent-rate negotiation are key review areas.
