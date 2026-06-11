# Research: sources/bpf-next/drivers/rtc/rtc-armada38x.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-armada38x.c`
- Purpose: Marvell Armada 38x / 7K/8K RTC driver with SoC-specific bridge timing setup, alarm support, and clock offset calibration.
- Important symbols: `armada38x_rtc_data` ops table; `rtc_delayed_write`; `rtc_update_38x_mbus_timing_params`/`rtc_update_8k_mbus_timing_params`; `read_rtc_register_38x_wa`; alarm ops; `armada38x_ppb_convert`; offset ops.
- Dependencies/config: MMIO, DT match data for 38x vs 8k, SoC-side interrupt registers, and wakeup PM.
- Integration role: abstracts SoC family differences behind `armada38x_rtc_data`, programs RTC bridge timing at probe/resume, and exposes read/set time, alarm, and offset APIs to the core.
- Risks/study notes: 38x has explicit errata workarounds, including duplicate dummy writes and majority-sample register reads. Offset math is nontrivial but documented inline; it is worth studying if frequency correction behavior matters.
