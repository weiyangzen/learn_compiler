# Research: sources/bpf-next/drivers/virtio/virtio_rtc_ptp.c

Source group: `group-003510-ed7c5da226b3`
Grouped report: `Docs/researches/groups/group-003510-ed7c5da226b3_research.md`

## `sources/bpf-next/drivers/virtio/virtio_rtc_ptp.c`
Purpose: exposes virtio RTC clocks as PTP clocks, including optional device/system cross-timestamp support.

Important symbols/configuration: `struct viortc_ptp_clock` carries `ptp_clock`, `ptp_clock_info`, `vio_clk_id`, and `have_cross`; weak `viortc_hw_xtstamp_params()` defaults to `-EOPNOTSUPP`; `viortc_ptp_info_template` defines unsupported adjust/set ops and supported read ops; `viortc_ptp_getcrosststamp()` bridges device-provided crosstamps into `get_device_system_crosststamp()`.

Dependencies: PTP kernel API, internal request helpers `viortc_read()`, `viortc_read_cross()`, `viortc_cross_cap()`, and platform-specific hw-counter mapping.

Integration role: registered by the core driver per exposed virtio RTC clock. Supplies read-only PHC semantics, plus crosststamp when both the kernel platform and device support the same counter source.

Risks: crosststamp depends on a strict match between current kernel clocksource snapshot and `viortc_hw_xtstamp_params()` output; unsupported or mismatched clocksource IDs return `-EOPNOTSUPP`; oversized nanosecond values are rejected before converting to `ktime_t`/`timespec64`.

Study notes: there are two capability gates for crosststamp: platform support (`viortc_hw_xtstamp_params`) and device support (`viortc_cross_cap`). If `have_cross` is false, `.getcrosststamp` is nulled before registration.
