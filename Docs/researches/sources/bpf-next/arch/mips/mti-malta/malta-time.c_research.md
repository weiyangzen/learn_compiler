# Research: sources/bpf-next/arch/mips/mti-malta/malta-time.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mti-malta/malta-time.c`
- Purpose: Malta timer/RTC/GIC timebase setup and IRQ routing helpers.
- Important symbols/config: `estimate_frequencies()` measures CPU and GIC clocks against RTC second boundaries; `get_c0_fdc_int()`, `get_c0_perfcount_int()`, and `get_c0_compare_int()` choose VEIC/GIC/CPU interrupt routes; `init_rtc()` enforces 32 KHz RTC mode; `plat_time_init()` publishes rounded CPU/GIC frequencies and may patch the DT `clock-frequency` of `mti,gic-timer`.
- Dependencies/integration: couples RTC CMOS, CP0 count, optional GIC counter, device tree, and Malta interrupt topology.
- Risks/study notes: frequency measurement depends on RTC update timing and uses IRQ-disabled sampling. The GIC DT patching path is runtime mutation, not static DT data.
