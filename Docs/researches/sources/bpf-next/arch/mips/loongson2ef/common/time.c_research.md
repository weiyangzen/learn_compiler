# Research: sources/bpf-next/arch/mips/loongson2ef/common/time.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/time.c`
Purpose: initializes timer frequency and persistent clock support. `plat_time_init()` sets `mips_hpt_frequency = cpu_clock_freq / 2` and programs the CS5536 MFGPT timer via `setup_mfgpt0_timer()`, while `read_persistent_clock64()` reads CMOS time. Risk is that all timer calibration hinges on `cpu_clock_freq` being set correctly earlier.
