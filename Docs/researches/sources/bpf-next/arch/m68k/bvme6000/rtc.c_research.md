# Research: sources/bpf-next/arch/m68k/bvme6000/rtc.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/bvme6000/rtc.c`
Minimal miscdevice RTC driver exposing `RTC_RD_TIME` and `RTC_SET_TIME` for the BVME6000 DP8570A-compatible clock. Important pieces are `rtc_ioctl()`, single-open gating via `rtc_status`, BCD conversions, privilege check with `CAP_SYS_ADMIN`, and `rtc_DP8570A_init()` guarded by `MACH_IS_BVME6000`; it depends on the same BVME RTC MMIO block as `config.c`, miscdevice/RTC uAPI, and user copy helpers. Integration is userspace RTC access after platform init; risks are code duplication with `bvme6000_hwclk()`, no module exit path, and date validation limited to the visible Gregorian range logic.
