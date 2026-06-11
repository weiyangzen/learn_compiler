# Research: sources/bpf-next/include/uapi/linux/rtc.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/rtc.h`
- Purpose: generic RTC userspace ABI for time, alarms, PLL correction, feature/parameter queries, and voltage-low reporting.
- Important symbols/config: `struct rtc_time`, `rtc_wkalrm`, `rtc_pll_info`, `rtc_param`; ioctl set `RTC_*`; feature IDs `RTC_FEATURE_*`; backup switch mode constants `RTC_BSM_*`.
- Dependencies/integration: standard ioctl-based `/dev/rtc*` interface; `_BITUL` is used for voltage-low flags.
- Risks: ioctl numbers overlap numerically across different command families but are differentiated by direction/type; `rtc_param` unions require correct interpretation from `param`.
- Study notes: header mixes legacy MC146818-style controls with newer generic parameter querying.
