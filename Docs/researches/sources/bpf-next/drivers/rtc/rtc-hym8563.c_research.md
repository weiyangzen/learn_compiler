# Research: sources/bpf-next/drivers/rtc/rtc-hym8563.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-hym8563.c`
Purpose: I2C RTC/alarm driver for HYM8563 with optional `clkout` provider support. Important symbols: BCD register masks, `hym8563_rtc_{read,set}_time()`, minute-resolution alarm programming with disable bits, `hym8563_clkout_*` ops under `CONFIG_COMMON_CLK`, and `hym8563_init_device()` clearing startup flags/interrupts. Dependencies/integration: I2C SMBus block access, RTC core, optional common clock framework, PM wake support. Risks/study notes: the threaded IRQ handler clears `CTL2_AF` but never calls `rtc_update_irq()`, so alarm events appear to be acknowledged in hardware without notifying the RTC core; the driver limits years to 2000-2099 because the century bit is unreliable.
