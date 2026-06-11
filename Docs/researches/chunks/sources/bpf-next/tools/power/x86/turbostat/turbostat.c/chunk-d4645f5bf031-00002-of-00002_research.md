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
