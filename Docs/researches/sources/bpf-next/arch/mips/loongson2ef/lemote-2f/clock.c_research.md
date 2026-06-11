# Research: sources/bpf-next/arch/mips/loongson2ef/lemote-2f/clock.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/clock.c`
Purpose: cpufreq throttling table and setter for Loongson2F. `loongson2_clockmod_table[]` enumerates duty-cycle based frequency entries and `loongson2_cpu_set_rate()` matches `rate_khz` then rewrites low chipcfg bits. Risk: frequencies are table-driven but actual programmed values are opaque `(driver_data - 1)` encodings.
