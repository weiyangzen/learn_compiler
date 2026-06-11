# Research: sources/bpf-next/arch/mips/loongson2ef/common/rtc.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/rtc.c`
Purpose: registers the legacy RTC as a `rtc_cmos` platform device. It exposes I/O and IRQ resources built from `RTC_PORT()` and `RTC_IRQ`, then registers at `device_initcall()` time. Straightforward integration glue with low risk.
