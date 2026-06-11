# Research: sources/bpf-next/drivers/rtc/rtc-vt8500.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-vt8500.c`
Purpose: MMIO RTC driver for VIA/WonderMedia VT8500 SoCs, supporting basic time/alarm operations.

Important symbols/configuration:
- Register and bitfield macros describe packed BCD time/date/alarm layout in `VT8500_RTC_*`.
- `struct vt8500_rtc` holds register base, alarm IRQ, `rtc_device`, and a spinlock.
- `vt8500_rtc_read_time()` / `vt8500_rtc_set_time()` map packed registers to `rtc_time`.
- Alarm matching is enabled by writing `ALARM_ENABLE_MASK` bits into `VT8500_RTC_AS`.

Dependencies:
- MMIO via `readl`/`writel`, platform IRQ/resource APIs, OF match `via,vt8500-rtc`.

Integration role:
- Minimal RTC driver for a SoC-integrated block.
- Probe enables RTC in 24-hour mode, registers one IRQ, and exposes a bounded RTC range through 2199.

Risks:
- `INVALID_TIME_BIT`, `VT8500_RTC_WS`, `VT8500_RTC_CL`, and `VT8500_RTC_ST` are defined but unused here; invalid-time handling is not implemented.
- `vt8500_rtc_remove()` comment says “Disable alarm matching” but writes `0` to `VT8500_RTC_IS` (interrupt status), not alarm setup register.
- No locking around ordinary register reads/writes besides IRQ clear path.

Study notes:
- Century handling is a single bit folded into `tm_year`, yielding 2000-2199 support.
- Alarm stores day/hour/min/sec only; month/year matching is absent in visible hardware interface.
