# Research: sources/bpf-next/drivers/perf/marvell_cn10k_ddr_pmu.c

Source group: `group-002971-cd1ff72d8375`
Grouped report: `Docs/researches/groups/group-002971-cd1ff72d8375_research.md`

## `sources/bpf-next/drivers/perf/marvell_cn10k_ddr_pmu.c`
- Purpose: Marvell CN10K/Odyssey DDR subsystem PMU driver with 8 programmable counters plus 2 fixed freerun read/write counters.
- Important symbols: `struct cn10k_ddr_pmu`, `struct ddr_pmu_platform_data`, `struct ddr_pmu_ops`, `ddr_perf_get_event_bitmap()`, and the CN10K vs Odyssey overflow handlers.
- Configuration surface: `events/` differs between CN10K and Odyssey; `format/` exposes a single `event` field in `config`; `cpumask` reports the owning CPU.
- Dependencies: platform resources from OF or ACPI, perf core, CPU hotplug, and an `hrtimer` because overflow detection is polled rather than IRQ-driven.
- Integration role: match data selects register layout and overflow semantics; CN10K installs `pmu_enable/disable`, Odyssey does not and instead handles per-counter restart in its overflow path.
- Risk: `cn10k_ddr_pmu_timer_period()` uses `ms_to_ktime(poll_period_sec * USEC_PER_SEC)`, which is a unit mismatch; the comment says seconds, but the code converts as if the input were milliseconds, making the poll interval 1000x too long.
- Risk: `cn10k_ddr_perf_event_add()` increments `active_events`, starts the timer, and allocates a counter before validating the programmable event bitmap; if validation fails, state is not unwound.
- Risk: `cpuhp_state_add_instance_nocalls()` in probe is called without checking its return value.
- Study notes: this file is a good example of using `platform_data + ops` to share most logic across two similar but behaviorally different PMU blocks.
