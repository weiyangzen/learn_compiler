# Research: sources/bpf-next/drivers/rtc/rtc-sd3078.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-sd3078.c`
- Purpose/integration: I2C/regmap RTC driver for SD3078 with basic time read/write support.
- Key symbols/deps: `sd3078_enable_reg_write()` unlocks protected registers; time is stored as BCD and hours can be read in 12h or 24h mode, while writes force 24h mode; probe enables write access and registers the RTC for years 2000-2099.
- Risks/study notes: `WRITE_PROTECT_EN` is compiled as `0`, so disable/reenable write protection is dead code in normal builds; probe permanently enables write access, which is a policy choice rather than strict protection.
