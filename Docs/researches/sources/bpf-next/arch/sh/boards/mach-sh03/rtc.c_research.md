# Research: sources/bpf-next/arch/sh/boards/mach-sh03/rtc.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-sh03/rtc.c`
Purpose: on-board SH03 RTC driver that exposes a discrete BCD-style RTC through `rtc-generic`. Important symbols: per-digit MMIO addresses, `sh03_rtc_gettimeofday()` with spinlock and stability retry, invalid-date reset logic forcing `1 Jan 2000`, `set_rtc_mmss()` updating only minutes/seconds with half-hour-timezone adjustment, and `rtc_generic_ops` registered at `arch_initcall`. Dependencies/integration: raw byte MMIO, RTC core, spinlock protection, platform device registration. Risks/study: set-time support is partial by design, and invalid RTC contents are silently rewritten during reads.
