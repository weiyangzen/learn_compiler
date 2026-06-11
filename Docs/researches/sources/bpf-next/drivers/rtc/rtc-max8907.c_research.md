# Research: sources/bpf-next/drivers/rtc/rtc-max8907.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-max8907.c`
- Purpose: MAX8907 PMIC RTC subdriver with time and alarm0 support.
- Important symbols/configuration: 8-byte register bursts, 12h/24h conversion helpers `regs_to_tm()` / `tm_to_regs()`, alarm control register `MAX8907_REG_ALARM0_CNTL`, alarm IRQ handler clears alarm control entirely.
- Dependencies/integration: parent MAX8907 MFD/regmap, RTC regmap IRQs, RTC core.
- Risks/study notes: only alarm0 is surfaced; enabling alarm writes magic `0x77` to control, implying match-on-full-date fields; handler disables alarm on every interrupt, so alarms are one-shot unless reprogrammed.
