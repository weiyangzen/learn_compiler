# Research: sources/bpf-next/drivers/rtc/rtc-nct3018y.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-nct3018y.c`
- Purpose: I2C RTC driver for Nuvoton NCT3018Y with alarm, voltage-status ioctl, and optional `clkout` provider.
- Important symbols: `NCT3018Y_REG_*`, alarm-control helpers `nct3018y_{set,get}_alarm_mode()`, `RTC_VL_READ` ioctl path, optional `clk_hw` support under `CONFIG_COMMON_CLK`.
- Dependencies/integration: SMBus byte/block operations, optional threaded IRQ, OF match `nuvoton,nct3018y`, optional clock provider via `of_clk_add_provider()`.
- Risks: alarm only covers seconds/minutes/hours, not calendar date; `enabled`/`pending` are populated from raw bit masks rather than normalized booleans; `set_alarm_mode()` always forces `NCT3018Y_BIT_CIE`, which may couple alarm control with other interrupt behavior.
- Study notes: `part_num` gates special `TWO`/`HF` handling for true NCT3018Y silicon; time read first checks status to reject unreliable low-voltage state.
