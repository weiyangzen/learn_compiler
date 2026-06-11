# Research: sources/bpf-next/tools/power/x86/turbostat/turbostat.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/power/x86/turbostat/turbostat.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/power/x86/turbostat/turbostat.c/chunk-d4645f5bf031-00001-of-00002_research.md` |
| 2 | 262144-317963 | `Docs/researches/chunks/sources/bpf-next/tools/power/x86/turbostat/turbostat.c/chunk-d4645f5bf031-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d4645f5bf031-00001-of-00002`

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

### Chunk 2: `chunk-d4645f5bf031-00002-of-00002`

## `sources/bpf-next/tools/power/x86/turbostat/turbostat.c`

Partial chunk of `turbostat.c` covering topology discovery, counter allocation/init, user-added counters, PMT telemetry mapping, command-line parsing, and `main()` orchestration.

**Purpose:** Implements the runtime setup and entry path for Linux `turbostat`: discover CPU topology, choose allowed CPUs, initialize MSR/perf/PMT/sysfs counters, parse options, then either dump/list counters, run a child command, or enter the sampling loop.

**Important symbols/configuration:**
- `topology_probe()`: builds CPU present/possible/effective/allowed sets, fills `cpus[]`, package/core/die/L3/node/module metadata, and enables topology BIC columns.
- `setup_all_buffers()`, `allocate_counters()`, `allocate_irq_buffers()`, `allocate_output_buffer()`: allocate global runtime data based on discovered topology.
- `turbostat_init()`: central init sequence: topology, MSR/perf access checks, CPUID/platform feature probing, perf/RAPL/C-state/LLC/L2/PMT setup.
- `add_counter()`, `add_perf_counter()`, `parse_add_command_msr()`: support `--add` for MSR, sysfs, and perf counters.
- PMT path: `pmt_mmio_open()`, `pmt_add_counter()`, `parse_add_command_pmt()`, `pmt_init()` map telemetry sysfs files and register bitfield counters.
- CLI options include `--add`, `--cpu`, `--Dump`, `--enable`, `--hide`, `--show`, `--interval`, `--num_iterations`, `--Summary`, `--no-msr`, `--no-perf`, `--list`, `--out`, `--version`.

**Dependencies visible in chunk:**
- Linux sysfs/procfs: `/sys/devices/system/cpu`, CPU topology files, cpuidle state files, `/proc/cmdline`, `/sys/fs/cgroup/cgroup.procs`, PMT telemetry path via `SYSFS_TELEM_PATH`.
- Linux APIs: `sched_setaffinity`, `CPU_ALLOC`/`CPU_SET_S`, `fork`, `execvp`, `waitpid`, `mmap`, `openat`, `fstatat`, `getrlimit`/`setrlimit`.
- Perf event plumbing via `open_perf_counter()`, `read_perf_type()`, `read_perf_config()`, `read_perf_scale()`.
- Many globals/macros from earlier file sections: `topo`, `cpus`, `sys`, `BIC_*`, `DO_BIC`, `PER_THREAD_PARAMS`, PMT constants, counter scope/type/format enums.

**Integration role:** This chunk is the program’s late-stage control plane. Earlier code likely defines counter reading/formatting and platform feature probes; this section wires those pieces into process startup, runtime topology, command-line behavior, and counter registration. `main()` performs option parsing, cpuidle probing, initialization, optional one-shot modes, child-command measurement, or continuous sampling.

**Risks and edge cases:**
- Heavy reliance on mutable global state makes ordering important; e.g. `cmdline()` must run before `turbostat_init()`, while cpuidle probing happens before topology init but depends on `master_cpu`.
- PMT mapping has fragile cleanup: `fd_pmt` is closed at `loop_cleanup_and_break` even when `openat(..., "telem")` failed, unless initialized elsewhere in unavailable code.
- `parse_add_command_*()` mutates the option string in place by replacing commas with NUL bytes.
- Several parse paths use `sscanf` and prefix matching; ambiguous or partially matching tokens may be accepted.
- `pmt_parse_from_path()` continues after parse/stat failures without always closing `fd_telem_dir` on those paths, visible as a possible fd leak.
- `topology_probe()` allocates many global buffers without visible cleanup in this chunk, probably acceptable for process lifetime but relevant for re-init paths.
- `set_rlimit()` raises `RLIMIT_NOFILE` to `MAX_NOFILE`; failure is fatal when running as root.
- Hybrid perf handling translates user device `cpu` into `cpu_core`/`cpu_atom` only when both sysfs devices exist.

**Study notes:**
- Follow `main()` first to understand mode selection.
- Then read `cmdline()` plus `parse_add_command_*()` to understand user-visible counter registration.
- For data flow, trace `setup_all_buffers()` → `topology_probe()` → `initialize_counters()` → `topology_update()`.
- For hardware dependencies, separate MSR, perf, sysfs cpuidle, and PMT paths; each has its own access checks and failure behavior.
