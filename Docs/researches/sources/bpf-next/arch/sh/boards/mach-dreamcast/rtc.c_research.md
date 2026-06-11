# Research: sources/bpf-next/arch/sh/boards/mach-dreamcast/rtc.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-dreamcast/rtc.c`
Purpose: Dreamcast RTC glue that exposes the AICA RTC as a `rtc-generic` platform device. Important symbols: `TWENTY_YEARS` encodes the 1950-to-1970 epoch shift, `AICA_RTC_SECS_H/L` are the 16-bit-backed MMIO halves, and `aica_rtc_gettimeofday()` / `aica_rtc_settimeofday()` use double-read / readback loops to stabilize a 32-bit seconds counter before converting with `rtc_time64_to_tm()` / `rtc_tm_to_time64()`. Dependencies/integration: raw MMIO helpers, RTC core, platform-device registration via `arch_initcall(aica_time_init)`. Risks/study: hard-coded epoch math and unchecked wrap assumptions are board-specific; no explicit lock exists, so correctness relies on the hardware’s simple counter semantics and retry loops.
