# Research: sources/bpf-next/drivers/watchdog/xilinx_wwdt.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/watchdog/xilinx_wwdt.c`
- Purpose: watchdog core driver for Xilinx Versal window watchdog, including calculation of closed/open windows from timeout and clock.
- Important symbols/config: `struct xwwdt_device`, module params `wwdt_timeout` and `closed_window_percent`, register layout constants, `xilinx_wwdt_start()` programming `FWR`/`SWR`, and ping via `WSW`.
- Dependencies/integration: platform MMIO resource, enabled clock, watchdog core support for `min_hw_heartbeat_ms`/`max_hw_heartbeat_ms`.
- Risks: no stop op, and `watchdog_set_nowayout(..., 1)` hardwires nowayout; timeout/window math has special handling when requested timeout exceeds hardware combined window width; misconfigured closed-window percentage is silently clamped to supported bounds with info logs.
- Study notes: this driver is interesting because the watchdog core worker can extend effective timeout when `max_hw_heartbeat_ms` is smaller than requested userspace timeout.
