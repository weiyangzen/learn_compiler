# Research: sources/bpf-next/drivers/perf/riscv_pmu.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/perf/riscv_pmu.c`
- Purpose: generic RISC-V perf PMU framework shared by concrete backends. It centralizes perf bookkeeping, userpage support, period programming, and per-CPU event tables.
- Important symbols/config: `struct riscv_pmu` is backend-defined in headers and is expected to supply hooks like `event_map`, `ctr_get_idx`, `ctr_start/stop/read`, `ctr_get_width`, `csr_index`, and optional mmap callbacks. `struct cpu_hw_events` per CPU stores active events.
- Core logic: `riscv_pmu_event_update()` does wrap-safe delta computation with a width mask from `ctr_get_width`; `riscv_pmu_event_set_period()` programs sampling periods conservatively to half the counter width; `arch_perf_update_userpage()` advertises rdpmc-like direct counter access and sched_clock conversion metadata.
- Perf integration: allocates a generic `pmu` in `riscv_pmu_alloc()`, wires `event_init/add/del/start/stop/read`, `event_idx`, and mmap/unmap hooks, and leaves hardware-specific policy to callers.
- Dependencies: Linux perf, sched_clock internals, CSR accessors, and `linux/perf/riscv_pmu.h`. `csr_read_num()` is a switch-unrolled CSR reader covering cycle/instret/HPM ranges.
- Risks/study notes: non-sampling events still use `sample_period` as overflow-management state; correctness depends on backend width reporting. `riscv_pmu_ctr_read_csr()` returns `-EINVAL` in an `unsigned long`, so callers must avoid treating that as a valid counter value.
