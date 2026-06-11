# Research: sources/bpf-next/arch/mips/kernel/csrc-r4k.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/csrc-r4k.c`
- Purpose: generic R4K CP0 Count-based clocksource and optional `sched_clock`.
- Important symbols: `clocksource_mips`, `rdhwr_count`, `rdhwr_count_usable`, cpufreq instability handling, `init_r4k_clocksource`.
- Dependencies/integration: uses CP0 Count, optional user-mode RDHWR exposure for VDSO, and cpufreq notifier to mark the source unstable.
- Risks/study notes: VDSO use is gated by a QEMU-bug probe; `sched_clock` is disabled when CPU frequency changes or multi-CPU stability guarantees are absent.
