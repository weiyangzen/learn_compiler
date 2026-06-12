# Chunk Research: chunk_5c04d191dbbc_0001

Source path: `sources/linux/tools/power/x86/turbostat/turbostat.c`  
Line range: 1-9442

## Scope

This chunk contains the front and middle of `turbostat.c`: global column definitions, platform feature tables, CPU/topology/counter data structures, MSR/perf/sysfs/PMT counter plumbing, the main sampling and formatting loop, power-management probes, CPUID processing, and the beginning of LLC/L2 perf initialization. The file continues after this chunk; `perf_l2_init()` is cut off at line 9442.

## APIs and Entry Points

- Column and BIC management:
  - `bic[]`, `enum bic_names`, `bic_enabled`, and `bic_present` define all built-in output columns and whether a column is requested and available.
  - `bic_groups_init()`, `bic_lookup()`, `bic_set_all()`, `bic_clear_bits()`, `bic_disable_msr_access()`, and `bic_disable_perf_access()` initialize, select, defer, or disable column sets.
  - `print_header()` emits enabled/present column headers, including dynamically added MSR, perf, and PMT counters.
- Platform detection and feature tables:
  - `struct platform_features`, `struct platform_data`, `turbostat_pdata[]`, `probe_platform_features()`, and `init_perf_model_support()` map CPUID family/model data to supported MSRs, RAPL domains, C-states, turbo ratio MSRs, perf cache events, TSC quirks, and vendor-specific behavior.
  - `process_cpuid()` identifies Intel/AMD/Hygon vendors, feature bits, invariant TSC, APERF/MPERF, DTS/PTM/HWP/EPB, hybrid support, CPUID.15/16 frequency data, and calls platform/perf-model lookup.
  - `counter_info_init()` mutates counter architecture tables after platform detection, swapping KNL/Atom MSRs and disabling MSR C1 entries when the platform lacks a dedicated C1 MSR.
- Counter acquisition APIs:
  - `get_msr_fd()`, `get_msr()`, `add_msr_counter()`, `get_msr_sum()`, and timer-driven `msr_sum_record()` provide direct MSR reads and long-running 32-bit RAPL wrap accumulation.
  - `perf_event_open()`, `open_perf_counter()`, `read_perf_type()`, `read_perf_config()`, `read_perf_scale()`, and `read_perf_rapl_unit()` wrap Linux perf syscalls and sysfs metadata parsing.
  - `get_smi_aperf_mperf()`, `get_cstate_counters()`, `get_rapl_counters()`, `get_perf_llc_stats()`, `get_perf_l2_stats()`, `perf_counter_info_read_values()`, and `pmt_read_counter()` populate per-thread/core/package snapshots.
  - `get_mp()` abstracts added MSR/sysfs counters, selecting direct MSR reads when `msr_num != 0` and sysfs file snapshots otherwise.
- Initialization/probing APIs:
  - `linux_perf_init()`, `linux_perf_init_hybrid_cpus()`, `msr_perf_init()`, `rapl_perf_init()`, `cstate_perf_init()`, `perf_llc_init()`, and the partially visible `perf_l2_init()` allocate descriptor arrays and open grouped perf counters when access and feature gates permit.
  - `probe_pm_features()` calls p-state, C-state, LPI, uncore, graphics, RAPL, and thermal probes and marks BIC presence based on detected hardware/sysfs/MSR access.
  - `probe_bclk()`, `probe_cst_limit()`, `probe_rapl()`, `probe_thermal()`, `probe_lpi()`, `probe_graphics()`, and `probe_intel_uncore_frequency()` discover runtime hardware capabilities and optional columns.
- Main sampling and output APIs:
  - `turbostat_loop()` drives interval mode with odd/even snapshots, restarts on topology/cgroup changes, delta computation, averaging, formatting, and output flushing.
  - `get_counters()`, `delta_cpu()`, `delta_thread()`, `delta_core()`, `delta_package()`, `compute_average()`, `format_all_counters()`, and `format_counters()` form the main measurement pipeline.
  - `for_all_cpus()` and `for_all_cpus_2()` iterate allowed CPUs in topology order, grouping SMT siblings after the first sibling of a core.

## Control Flow

The setup path starts with BIC initialization and command-line selection in code outside or later in the file, then `process_cpuid()` selects vendor/platform features and marks baseline columns such as IRQ, NMI, and TSC MHz as present. Power-management probes then mark optional BICs based on sysfs and MSR availability. Perf/MSR/cstate/RAPL initialization builds per-CPU or per-domain descriptor arrays according to both requested columns and detected feature support.

The periodic control flow in `turbostat_loop()` is:

1. Install SIGINT/SIGUSR1 handlers and try to raise process priority.
2. Snapshot `/proc` and sysfs side-channel counters, then collect the first `even` CPU counter snapshot.
3. Sleep or watch stdin for `q`/EOF.
4. Snapshot `/proc` and sysfs again, collect `odd`, compute `odd - even`, update platform deltas, compute the system average, format rows, and flush.
5. Repeat in the opposite direction (`even - odd`) until interrupted or `num_iterations` is reached.
6. Reinitialize buffers and perf/MSR state when CPU presence, effective cgroup CPUs, migration, or counter reads indicate a topology/configuration change.

Counter collection is layered by scope. `get_counters()` migrates onto the target CPU, captures timestamps and TSC locally, reads thread counters for every allowed CPU, then reads core counters only for first threads in a core, then reads package counters only for first cores in a package. This prevents duplicate per-core/per-package sampling while preserving per-thread rows.

Formatting follows the same hierarchy. `format_counters()` prints topology and thread values first, skips per-core data on non-first SMT siblings, and skips per-package data on non-first package cores. Summary rows use `average.*` and print placeholder topology fields.

## State and Data Model

- Global runtime flags include `debug`, `quiet`, `summary_only`, `dump_only`, `list_header_only`, `no_msr`, `no_perf`, `rapl_joules`, `has_*` CPUID/platform booleans, and output state (`outf`, `output_buffer`, `outp`).
- CPU topology is stored in `cpus[]` and `topo`, with CPU masks for present, possible, effective, allowed, affinity, optional user subset, and hybrid perf PMU CPU sets.
- Samples are double-buffered in `even` and `odd`, each with `thread_data`, `core_data`, and `pkg_data` arrays. `average` is reused for the computed summary row.
- `thread_data` carries timestamp/TSC/APERF/MPERF/C1/SMI/IRQ/NMI/instruction/cache counters, APIC IDs, CPU type, and added thread counters.
- `core_data` carries C3/C6/C7, module C6, core temperature, per-core RAPL, throttle count, and added core counters.
- `pkg_data` carries package C-states, LPI residency, extended C0 counters, graphics/SAM residency/frequencies, package/domain RAPL counters, package temperature, uncore MHz, die C6, and added package counters.
- `rapl_counter_info_perdomain`, `ccstate_counter_info`, and `msr_counter_info` store per-domain/per-CPU source selection: each logical counter can be `COUNTER_SOURCE_NONE`, `COUNTER_SOURCE_PERF`, or `COUNTER_SOURCE_MSR`.
- Dynamically added counters live in `sys.tp`, `sys.cp`, `sys.pp` for MSR/sysfs, `sys.perf_*` for perf, and `sys.pmt_*` for PMT. This chunk reads and formats them; parsing and creation continue later in the file.
- PMT state includes `pmt_mmios` mmap descriptors and linked `pmt_counter` lists whose domains point directly into mapped telemetry memory.

## Dependencies

- Kernel and libc headers: MSR macros from `MSRHEADER`, Intel VFM constants from `INTEL_FAMILY_HEADER`, `BUILD_BUG_HEADER`, Linux perf APIs, cpuid intrinsics, sched affinity, capabilities, signals, timers, and sysfs/procfs file APIs.
- Runtime device/filesystem dependencies:
  - MSR devices at `/dev/cpu/%d/msr` or Android-style `/dev/msr%d`.
  - `/proc/stat`, `/proc/interrupts`, `/proc/sys/kernel/perf_event_paranoid`.
  - CPU topology and cpuidle/cpufreq sysfs under `/sys/devices/system/cpu`.
  - perf event source metadata under `/sys/bus/event_source/devices`.
  - RAPL sysfs under `/sys/class/powercap`.
  - graphics residency/frequency sysfs under `/sys/class/drm` or legacy graphics paths.
  - PMT telemetry root `/sys/class/intel_pmt`.
- Privilege dependencies:
  - MSR access may require root or `CAP_SYS_RAWIO`.
  - perf counters may be blocked by perf paranoia or permissions.
  - scheduler priority changes may fail harmlessly.
- Later-file dependencies visible as declarations or calls:
  - `setup_all_buffers()`, `added_perf_counters_init()`, `pmt_init()`, `add_counter()`, and dynamic counter parsing/building are referenced here but implemented outside this chunk or beyond the inspected region.

## Risks and Edge Cases

- Many helpers terminate the process via `err()`/`errx()` on read or parse failures. This is appropriate for a command-line tool but creates abrupt exits for transient sysfs/perf/MSR failures.
- Several buffers use fixed path or name sizes (`PATH_BYTES`, `NAME_BYTES`, stack `char path[128]`/`[256]`), so new sysfs naming schemes or long user-provided counter names can truncate or fail.
- Global mutable state is extensive. Reinitialization frees and reallocates many arrays; any missed descriptor or stale pointer in later code can become a use-after-free or leak.
- `msr_sum_record()` uses `SIGEV_THREAD` timer callbacks that walk CPU counters while the main loop also reads counters. The code is designed for wrap accumulation but shares global `per_cpu_msr_sum` without explicit locking.
- RAPL and PMT conversion assumes valid unit/scale metadata and uses assertions for some invariants. Assertions can abort on unexpected kernel behavior or new hardware.
- `pmt_gen_value_mask()` shifts plain `1`, which is an `int`, for bit positions derived from PMT metadata. Widths near or above 32 may rely on implementation behavior unless the compiler promotes as intended; `msb == 63` is special-cased but intermediate widths remain sensitive.
- `initialize_cpu_set_from_sysfs()` returns without closing `fp` on the success path, leaking the file descriptor.
- `read_perf_rapl_unit()` does not initialize `unit_buffer` before calling `strcmp()` if `read_perf_counter_info()` fails.
- `set_node_data()` increments `cpu_count` for the initial CPU and again while scanning including the same CPU, which may overcount when deciding to break early.
- Some code paths mark BIC presence based on any CPU/domain success, while read-time code expects data arrays/descriptors for specific domains. Partially available hardware can produce skipped descriptors, zero data, or read failures depending on source type.
- The chunk ends mid-function inside `perf_l2_init()`, so risks for hybrid L2 event setup are incomplete here.

## Unresolved Cross-Chunk References

- `perf_l2_init()` continues after line 9442. The handling for e-core/l-core PMUs, final BIC presence updates, and cleanup behavior are unresolved in this chunk.
- Topology construction is only partially represented here. Functions such as `topology_probe()`, counter allocation, master CPU selection, and final setup are beyond the chunk boundary.
- Dynamic counter creation is only referenced. `add_counter()`, perf added counter construction, PMT parser, command-line `--add` parsing, and deferred show/hide consumption appear later.
- Program entry (`main()`), command-line parsing, one-shot command mode, and child process handling are outside this chunk, though this chunk provides most runtime machinery they call.
- The complete PMT initialization path is not present here. This chunk defines PMT structures/read helpers and references `pmt_init()`, but mmap/open/discovery details continue later.
- File-level behavior depends on later code deciding the order of `process_cpuid()`, `counter_info_init()`, `probe_pm_features()`, topology setup, and allocation. This chunk shows the callees and state effects but not the final orchestration.
