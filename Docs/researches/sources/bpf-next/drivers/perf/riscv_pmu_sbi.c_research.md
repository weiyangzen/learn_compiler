# Research: sources/bpf-next/drivers/perf/riscv_pmu_sbi.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/perf/riscv_pmu_sbi.c`
- Purpose: full-featured RISC-V PMU backend using the SBI PMU extension, including hardware/raw/cache event mapping, counter allocation, filtering, sampling IRQs, user access policy, and optional snapshot shared memory.
- Important symbols/config: `pmu_hw_event_map` and `pmu_cache_event_map` translate perf generic/cache events to SBI event encodings; raw events use `config[63:62]` to distinguish hardware raw vs firmware/platform firmware events. Global mode `sysctl_perf_user_access` controls userspace `SCOUNTEREN` exposure (`NO_USER_ACCESS`, `USER_ACCESS`, `LEGACY`).
- Counter/IRQ logic: `pmu_sbi_ctr_get_idx()` asks firmware for a matching counter with exclusion flags from `pmu_sbi_get_filter_flags()`, then marks per-CPU hardware/firmware counter bitmaps. Overflow handling stops used counters, reads overflow status either from CSRs or snapshot shared memory, updates sampling events, reloads periods, and restarts only the appropriate counters.
- Snapshot support: if SBI v2.0+ accepts `SBI_EXT_PMU_SNAPSHOT_SET_SHMEM`, the driver allocates one page per CPU, uses a static key for fast-path checks, and prefers shared-memory reads/stops to reduce SBI call overhead and preserve overflow state.
- Integration role: probes SBI availability at init, sets up CPU hotplug hooks, optional percpu IRQs for SSCOFPMF/vendor extensions, CPU PM notifiers, perf PMU registration as `"cpu"`, and a `kernel/perf_user_access` sysctl. It also suppresses the legacy backend once active.
- Dependencies: SBI extension calls, vendor alternatives for T-Head/Andes overflow CSRs, perf core, cpuhp, CPU PM, workqueue-based validation of standard event availability, and per-CPU shared state.
- Risks/study notes: this file is highly stateful and version-sensitive. Correctness depends on SBI spec version gates, vendor-specific overflow semantics, and careful synchronization between mmap user access flags, `SCOUNTEREN`, and event mapping. The async `check_std_events_work` is flushed before mapping events to avoid exposing unsupported generic events.
