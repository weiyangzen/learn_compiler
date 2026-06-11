## `sources/bpf-next/tools/power/x86/turbostat/turbostat.c`

**Purpose:** This is the main implementation of `turbostat`, a Linux x86 power/performance telemetry tool. This chunk covers column definitions, platform feature tables, topology-aware counter storage, MSR/perf/sysfs/PMT counter acquisition, delta/average computation, formatting, probing, and the main interval loop.

**Important symbols and configuration:**
- Built-in output columns are defined by `bic[]` and indexed by `enum bic_names`; the order must remain synchronized.
- Column enablement/presence uses `cpu_set_t` bitsets: `bic_enabled`, `bic_present`, and groups such as `bic_group_topology`, `bic_group_frequency`, `bic_group_idle`, `bic_group_cache`.
- `struct platform_features` and `turbostat_pdata[]` map Intel VFM family/model IDs to supported MSRs, RAPL domains, c-states, turbo ratio MSRs, clock sources, and quirks.
- AMD/Hygon support is handled separately in `probe_platform_features()`, with `amd_features_with_rapl` for Fam17h+ RAPL.
- Counter backends are abstracted through `enum counter_source`: `COUNTER_SOURCE_PERF`, `COUNTER_SOURCE_MSR`, or none.
- Runtime data is split by scope:
  - `struct thread_data`
  - `struct core_data`
  - `struct pkg_data`
  - `struct platform_counters`
- Added counters support MSR, perf, and PMT paths via `struct msr_counter`, `struct perf_counter_info`, and `struct pmt_counter`.

**Dependencies and external interfaces:**
- Direct CPU access: CPUID intrinsics, `rdtsc`, CPU affinity via `sched_setaffinity`.
- MSR access: `/dev/cpu/%d/msr` or Android-style `/dev/msr%d`, requiring `CAP_SYS_RAWIO` or readable device nodes.
- perf access: `perf_event_open`, `/sys/bus/event_source/devices/...`.
- sysfs/procfs: `/proc/stat`, `/proc/interrupts`, cpuidle, cpufreq, powercap RAPL, DRM graphics telemetry, Intel uncore frequency, cgroup effective CPU set.
- PMT telemetry: default `SYSFS_TELEM_PATH` is `/sys/class/intel_pmt`; PMT MMIO regions are represented but full setup is outside this chunk.

**Integration role:**
- `process_cpuid()` identifies vendor, family/model, CPUID features, platform table entry, invariant TSC, APERF/MPERF, HWP, EPB, hybrid support, and initial BIC presence.
- `probe_pm_features()` orchestrates probing for pstates, cstates, LPI, uncore frequency, graphics, RAPL, thermal, and misc MSRs.
- `linux_perf_init()`, `msr_perf_init()`, `rapl_perf_init()`, `cstate_perf_init()`, `perf_llc_init()`, and `perf_l2_init()` initialize backend descriptors.
- `turbostat_loop()` runs the interval mode: snapshot proc/sysfs, collect even/odd counter sets, compute deltas, average across topology, format, flush, and restart on topology/config changes.
- `re_initialize()` tears down and rebuilds runtime buffers when CPU availability or cgroup CPU effective set changes.

**Risks and sharp edges:**
- Many fixed-size buffers use `sprintf`/`snprintf`; most paths are bounded by constants, but path growth and sysfs name assumptions are recurring risk points.
- Several arrays depend on exact enum sizes and ordering, guarded in places by `BUILD_BUG_ON`, but `bic[]` and `enum bic_names` synchronization is manual.
- `pmt_gen_value_mask()` uses `1 << ...` with `int` literal semantics; high bit widths may be risky unless compiled where `unsigned long` promotion behaves as intended.
- `initialize_cpu_set_from_sysfs()` returns without closing `fp` on success, which is a visible file descriptor leak in this chunk.
- Some assertions use `cpu <= ccstate_counter_info_size` / `cpu <= msr_counter_info_size`; for zero-based arrays this appears off by one if `cpu == size`.
- The main loop exits on some counter read failures but restarts on others; backend initialization and read errors need careful study before changing behavior.
- The chunk ends mid-`perf_l2_init()`, so L2 hybrid handling is incomplete here.

**Study notes:**
- Start with the BIC lifecycle: initialized in `bic_groups_init()`, marked present by probes, filtered by `--show/--hide`, printed by `print_header()`, populated by `get_counters()`, and formatted by `format_counters()`.
- Understand topology traversal through `for_all_cpus()` and `for_all_cpus_2()` before modifying counter logic; they intentionally group HT siblings under the first thread/core/package.
- RAPL uses both perf and MSR fallback paths. `rapl_counter_arch_infos[]` is the central mapping from platform feature masks to perf names/MSR offsets/output columns.
- C-state counters follow a similar model via `ccstate_counter_arch_infos[]`, with special handling for software-derived C1 residency.
- The even/odd buffer design is important: raw snapshots alternate between `even` and `odd`, then deltas are stored into the older buffer and averaged/formatted from there.
