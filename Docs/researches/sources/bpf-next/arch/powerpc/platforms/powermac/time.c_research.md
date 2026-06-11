# Research: sources/bpf-next/arch/powerpc/platforms/powermac/time.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/time.c`
- Purpose: PowerMac time setup: read boot-time RTC/XPRAM state and calibrate decrementer frequency, especially on PPC32 via VIA timer 1.
- Important symbols/config: `pmac_time_init()` reads GMT/DST from XPRAM when `CONFIG_NVRAM && CONFIG_PPC32`; `pmac_get_boot_time()`, `pmac_get_rtc_time()`, `pmac_set_rtc_time()` dispatch on `sys_ctrler`; `via_calibrate_decr()` drives VIA timer registers directly.
- Dependencies/integration: depends on controller-specific RTC providers (`cuda`, `pmu`, `smu`), OF resource lookup for `via-*` nodes, early MMIO mapping, and generic timebase setup via `generic_calibrate_decr()`.
- Risks/study notes: calibration deliberately overrides OF-provided frequency on specific machines, so platform compatibility tables matter; VIA calibration is only attempted on selected PPC32 systems. The machine-compatibility checks in `pmac_calibrate_decr()` are the key policy logic.
