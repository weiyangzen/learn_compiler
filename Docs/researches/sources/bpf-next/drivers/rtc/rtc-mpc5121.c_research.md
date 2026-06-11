# Research: sources/bpf-next/drivers/rtc/rtc-mpc5121.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mpc5121.c`
- Purpose: Combined RTC driver for Freescale `mpc5121` and `mpc5200` blocks, with divergent timekeeping models selected by DT compatibility.
- Important symbols: `struct mpc5121_rtc_regs`, `struct mpc5121_rtc_data`, variant ops tables `mpc5121_rtc_ops` and `mpc5200_rtc_ops`, `mpc5121_rtc_update_smh()`, alarm and periodic IRQ handlers.
- Dependencies/integration: MMIO via `devm_platform_ioremap_resource()`, DT IRQ mapping via `irq_of_parse_and_map()`, RTC core, OF match entries `fsl,mpc5121-rtc` and `fsl,mpc5200-rtc`.
- Risks: `mpc5121` abuses `target_time` as a software offset because `actual_time` is read-only; probe clears `RTC_FEATURE_UPDATE_INTERRUPT` even though `mpc5121_rtc_handler_upd()` can report `RTC_UF`; alarm only programs minute/hour and forces date fields to `-1`.
- Study notes: `mpc5121` time is `actual_time + target_time`, while `mpc5200` uses explicit calendar registers; `keep_alive` bit `0x02` is treated as battery/oscillator failure.
