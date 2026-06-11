# Research: sources/bpf-next/drivers/rtc/rtc-mpfs.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mpfs.c`
- Purpose: RTC/alarm driver for Microchip PolarFire SoC (`mpfs`) using a split lower/upper time representation and wake IRQs.
- Important symbols: register offsets `CONTROL_REG`..`DATETIME_UPPER_REG`, control/mode bits, `mpfs_rtc_start()`, `mpfs_rtc_clear_irq()`, `mpfs_rtc_ops`.
- Dependencies/integration: platform MMIO driver with enabled clocks (`rtc`, `rtcref`), wake IRQ via `devm_pm_set_wake_irq()`, DT match `microchip,mpfs-rtc`.
- Risks: `mpfs_rtc_readalarm()` reconstructs alarm time in the opposite lower/upper order from `setalarm()` and `readtime()`, which looks inconsistent; `clk_get_rate(devm_clk_get(..., "rtcref"))` does not check for `ERR_PTR`; writing `mode = MODE_WAKE_EN | MODE_WAKE_CONTINUE` can overwrite unrelated mode bits.
- Study notes: setting time requires `CONTROL_UPLOAD_BIT` plus polling with `read_poll_timeout`; alarm mode bypasses compare registers by writing all-ones masks.
