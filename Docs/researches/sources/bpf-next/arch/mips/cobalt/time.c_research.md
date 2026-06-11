# Research: sources/bpf-next/arch/mips/cobalt/time.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/time.c`
- Purpose: calibrates the MIPS high-precision timer using GT64111 timer0 over a 100 ms PIT-driven interval.
- Important symbols: `plat_time_init`, `GT641XX_BASE_CLOCK`.
- Dependencies/config: PIT setup, GT641xx timer helpers, MIPS `read_c0_count`.
- Integration role: establishes `mips_hpt_frequency` for the platform.
- Risks: calibration relies on polling timer state transitions and assumes stable 50 MHz bridge timing.
- Study notes: timer0 state is sampled `HZ / 10` times to measure a 100 ms interval, then the delta is multiplied by 10.
