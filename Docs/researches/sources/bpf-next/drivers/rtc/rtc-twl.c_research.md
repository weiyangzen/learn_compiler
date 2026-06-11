# Research: sources/bpf-next/drivers/rtc/rtc-twl.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-twl.c`
Purpose: RTC driver for TI TWL4030/TWL6030-class PMICs, with time, alarm, wakeup, and small battery-backed NVRAM exposure.

Important symbols/configuration:
- `enum twl_class` selects `TWL_4030` vs `TWL_6030`; register maps differ (`twl4030_rtc_reg_map`, `twl6030_rtc_reg_map`).
- `struct twl_rtc` caches `rtc_irq_bits`, wake state, reg map, and PM state.
- `set_rtc_irq_bit()` / `mask_rtc_irq_bit()` manage interrupt-enable cache and hardware state.
- `twl_rtc_read_time()` contains TWL6030-specific `GET_TIME`/`RTC_V_OPT` shadow-register sequencing.
- Probe optionally registers RTC-backed NVMEM regions.

Dependencies:
- TWL I2C helper API (`twl_i2c_read*`, `twl_i2c_write*`), TWL class detection, TWL6030 interrupt mask helpers.
- Device tree presence is required in probe.

Integration role:
- Provides the RTC function for a larger TWL MFD stack.
- Bridges both RTC and battery-backed storage to generic Linux subsystems (`rtc`, `nvmem`).

Risks:
- `twl_rtc_set_time()` stops RTC before writing; a failed block write can leave the clock stopped.
- Alarm enabled state is reported from cached `rtc_irq_bits`, not freshly read hardware state.
- TWL4030 interrupt clear path has an in-code FIXME: extra ISR read may clear unrelated interrupt status.

Study notes:
- Good example of variant handling by register map indirection instead of duplicated logic.
- Wakeup state is coupled to `alarm_irq_enable`, not just suspend/resume hooks.
