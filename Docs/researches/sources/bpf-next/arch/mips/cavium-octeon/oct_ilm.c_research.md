# Research: sources/bpf-next/arch/mips/cavium-octeon/oct_ilm.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/oct_ilm.c`
- Purpose: debug module that measures interrupt latency using a CIU timer and exposes results through `debugfs`.
- Important symbols: `struct latency_info`, ISR `cvm_oct_ciu_timer_interrupt`, timer helpers `start_timer`/`disable_timer`, debugfs hooks `oct_ilm_show` and `reset_statistics`.
- Dependencies/config: uses timer `TIMER_NUM 3`, CIU timer CSRs, `read_c0_cvmcount`, `octeon_get_clock_rate`, `octeon_get_io_clock_rate`, and `debugfs`.
- Integration role: standalone diagnostics module, not core platform code; measures elapsed cycles between timer programming and interrupt arrival.
- Risks: global state `li` is unsynchronized between IRQ context and readers; average computation divides by `interrupt_cnt` without guarding the initial zero case; debugfs file modes appear write-only (`0222`) even for `statistics`.
- Study notes: measured latency uses `timer_start1 + cpu_interval`; `timer_start2` is collected but unused in reporting, so compare intent vs. implementation if extending it.
