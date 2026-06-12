# Chunk Research: chunk_f51ac1e97360_0002

Source path: `sources/linux/tools/power/x86/turbostat/turbostat.c`
Line range: 9443-11720

## Scope

This chunk covers the final startup and command-line half of `turbostat.c`: topology discovery, counter buffer allocation, access checks, user-added MSR/perf/PMT counter registration, PMT MMIO mapping, cpuidle synthetic counter probing, command-line parsing, resource-limit setup, and `main()`.

The chunk starts inside the tail of `perf_l2_init()` and ends at the closing brace of `main()`. The preceding lines contain the beginning of L2 perf setup and the later execution loop helpers used by `main()` are defined outside this chunk.

## APIs And Entry Points

- `dir_filter(const struct dirent *dirp)` filters `/dev/cpu` directory entries by numeric first character.
- `set_thread_siblings(struct cpu_topology *thiscpu)` allocates and fills per-CPU sibling sets from sysfs `thread_siblings_list`, assigns `ht_id` values, and records sibling CPU ids.
- `topology_probe(bool startup)` builds global CPU topology and CPU sets: present, possible, effective, allowed, and affinity sets; fills `cpus[]`; computes package, die, L3, node, module, core, and thread counts; and exposes topology-related BIC columns.
- Buffer setup helpers allocate runtime state: `allocate_counters_1()`, `allocate_counters()`, `init_counter()`, `initialize_counters()`, `allocate_output_buffer()`, `allocate_fd_percpu()`, `allocate_irq_buffers()`, `update_topo()`, `topology_update()`, and `setup_all_buffers()`.
- Startup checks include `set_master_cpu()`, `has_added_counters()`, `check_msr_access()`, `check_perf_access()`, and `perf_has_hybrid_devices()`.
- User-added perf counter initialization is handled by `added_perf_counters_init_()` and `added_perf_counters_init()`.
- PMT helpers include `parse_telem_info_file()`, `pmt_mmio_open()`, `pmt_mmio_find()`, `pmt_get_counter_pointer()`, `pmt_add_guid()`, `pmt_find_counter()`, `pmt_get_scope_root()`, `pmt_counter_add_domain()`, `pmt_add_counter()`, and `pmt_init()`.
- Runtime orchestration APIs include `turbostat_init()`, `affinitize_child()`, `fork_it()`, `get_and_dump_counters()`, `print_version()`, and `print_bootcmd()`.
- User counter registration is exposed through `find_msrp_by_name()`, `add_counter()`, `make_perf_counter_info()`, `add_perf_counter()`, `parse_add_command_msr()`, `starts_with()`, `pmt_parse_from_path()`, `parse_add_command_pmt()`, and `parse_add_command()`.
- Deferred cpuidle counter and command parsing helpers include `is_deferred_add()`, `is_deferred_skip()`, `verify_deferred_consumed()`, `probe_cpuidle_residency()`, `cpuidle_counter_wanted()`, `probe_cpuidle_counts()`, `parse_cpu_command()`, `cmdline()`, `set_rlimit()`, and `main()`.

## Control Flow

The startup path in `main()` first initializes BIC groups, attempts to move itself into the root cgroup by writing `0\n` to `/sys/fs/cgroup/cgroup.procs`, sets `outf` to `stderr`, parses the command line, optionally prints version and kernel command line, probes cpuidle synthetic counters, verifies deferred show/hide requests, raises `RLIMIT_NOFILE` when running as root, and calls `turbostat_init()`.

`turbostat_init()` performs the main initialization sequence: `setup_all_buffers(true)`, `set_master_cpu()`, MSR and perf access checks, CPUID/platform feature discovery, built-in counter metadata setup, MSR/perf/RAPL/C-state/LLC/L2 perf initialization, user-added perf counter opening, PMT setup, CPU-type sampling, and final IPC/TSC-related BIC enablement.

After initialization, `main()` records MSR sums unless `--no-msr` is active, then chooses exactly one execution mode: dump counters and exit, list headers and exit, run a child command through `fork_it()`, or enter `turbostat_loop()` for continuous sampling.

`fork_it()` snapshots proc/sysfs state, reads initial counters into `EVEN_COUNTERS`, forks and runs the requested command with child affinity broadened to `cpu_possible_set` when possible, waits for the child, reads final counters into `ODD_COUNTERS`, computes deltas/averages, formats output, prints elapsed time, flushes stderr, and returns the child exit status.

Command-line parsing is two-pass. The first `getopt_long_only()` pass recognizes `--no-msr` and `--no-perf` before any `--add` processing. The second pass handles `--add`, `--cpu`, dump/debug/enable/hide/show/list/interval/output/quiet/summary/TCC/version options and leaves trailing argv entries for `fork_it()`.

`parse_add_command()` dispatches to PMT parsing when the option starts with `pmt`; otherwise it uses MSR/sysfs/perf parsing. The MSR path tokenizes the original option string in-place on commas, recognizes counter source, width, scope, type, and format, synthesizes a column name when omitted, then calls `add_perf_counter()` or `add_counter()`. The PMT path parses named fields like `name=`, `type=`, `domain=`, `format=`, `offset=`, `lsb=`, `msb=`, `guid=`, `seq=`, or `path=`, validates required fields, optionally resolves a direct sysfs path to GUID and sequence, then calls `pmt_add_counter()`.

PMT initialization maps sysfs telemetry files under `SYSFS_TELEM_PATH` by GUID. `pmt_mmio_open()` iterates sorted telemetry directories, reads `guid`, `size`, and `offset`, mmaps `telem`, and chains `struct pmt_mmio` records in sysfs order so `seq=` selects a stable occurrence. `pmt_add_counter()` validates bit ranges and offsets, creates or reuses a named `struct pmt_counter` in the scope-specific PMT list, rejects conflicting metadata for reused names, and stores per-domain pointers into the mapped MMIO.

Cpuidle probing is deliberately late enough to know `master_cpu` only by global default usage assumptions: `main()` calls `probe_cpuidle_residency()` and `probe_cpuidle_counts()` before `turbostat_init()`, while `master_cpu` is still its global initial value unless set elsewhere outside the chunk. These functions inspect `/sys/devices/system/cpu/cpu%d/cpuidle/state*/name`, derive display names, consult BIC/deferred add/skip state, and register sysfs counters via `add_counter()`.

## State And Data Effects

- Allocates and assigns global CPU topology state: `cpus`, `cpu_present_set`, `cpu_possible_set`, `cpu_effective_set`, `cpu_allowed_set`, `cpu_affinity_set`, and size fields.
- Updates `topo` fields including `num_cpus`, `max_cpu_num`, `max_core_id`, `max_die_id`, `max_l3_id`, `max_node_num`, `min_module_id`, `max_module_id`, `num_die`, `num_packages`, `cores_per_pkg`, `threads_per_core`, `allowed_cpus`, `allowed_cores`, and `allowed_packages`.
- Calls `sched_setaffinity()` during topology setup to restrict turbostat to the allowed CPU set; `affinitize_child()` later attempts to broaden child affinity.
- Allocates counter storage for `average`, `even`, and `odd`; initializes per-thread `cpu_id` fields and first CPU markers for cores and packages.
- Allocates output, IRQ, NMI, MSR fd, perf fd, and user-added perf domain fd buffers.
- Mutates global BIC masks and flags: `BIC_PRESENT()`, `bic_disable_msr_access()`, `bic_disable_perf_access()`, `CLR_BIC()`, `bic_lookup()`, `bic_set_all()`, `bic_clear_bits()`, `dump_only`, `list_header_only`, `quiet`, `summary_only`, `shown`, `debug`, `rapl_joules`, `force_load`, `no_msr`, and `no_perf`.
- Builds linked lists for user-added counters: `sys.tp`, `sys.cp`, `sys.pp`, `sys.perf_tp`, `sys.perf_cp`, `sys.perf_pp`, `sys.pmt_tp`, `sys.pmt_cp`, and `sys.pmt_pp`.
- Tracks deferred counter requests by mutating `deferred_add_consumed` and `deferred_skip_consumed`.
- Opens files and descriptors in sysfs, procfs, perf events, PMT telemetry files, command output files, and possibly `/sys/fs/cgroup/cgroup.procs`.
- Maps PMT telemetry files with `mmap()` and stores raw mapped pointers for later counter reads.

## Dependencies

- Topology setup depends on helpers and globals defined earlier: `set_max_cpu_num()`, `for_all_proc_cpus()`, `count_cpus()`, `mark_cpu_present()`, `initialize_cpu_set_from_sysfs()`, `update_effective_set()`, `clear_ht_id()`, `set_cpu_hybrid_type()`, `get_package_id()`, `get_die_id()`, `get_l3_id()`, `get_physical_node_id()`, `get_module_id()`, `get_core_id()`, `set_node_data()`, CPU set macros, `cpu_is_not_present()`, and `cpu_is_not_allowed()`.
- Counter traversal and formatting depend on `for_all_cpus()`, `for_all_cpus_2()`, `get_counters()`, `dump_counters()`, `delta_cpu()`, `delta_platform()`, `compute_average()`, `format_all_counters()`, `print_header()`, `flush_output_stdout()`, and `flush_output_stderr()`.
- Perf setup depends on `read_perf_type()`, `read_perf_config()`, `read_perf_scale()`, `open_perf_counter()`, `cpu_to_domain()`, perf PMU type discovery, and perf access checks such as `has_perf_instr_count_access()` and `has_perf_llc_access()`.
- PMT code depends on constants and helpers outside this chunk: `SYSFS_TELEM_PATH`, PMT GUID/offset/bit constants, `ROUND_UP_TO_PAGE_SIZE`, `pmt_diriter_*`, `pmt_counter_resize()`, `struct pmt_mmio`, `struct pmt_counter`, and PMT data type definitions.
- Command-line option handling depends on GNU-style `getopt_long_only()`, global option strings, `help()`, `fopen_or_die()`, `print_version()`, `parse_cpu_str()`, `bic_lookup()`, and global option state.
- User-added MSR/sysfs counters depend on `struct msr_counter`, `struct sysfs_path`, `MAX_ADDED_*` limits, `NAME_BYTES`, `PATH_BYTES`, and read/format logic in earlier chunks.
- The final runtime mode depends on `msr_sum_record()` and `turbostat_loop()` defined outside this line range.

## Risks And Invariants

- `topology_probe()` reallocates global topology and CPU sets without visible cleanup in this chunk. If called repeatedly during runtime reinitialization, ownership and freeing behavior must be checked in other chunks.
- Several allocations are fatal via `err()`/`errx()`, but `added_perf_counters_init_()` allocates `domain_visited` without checking for NULL before `memset()`.
- `set_thread_siblings()` writes `cpus[cpu].ht_sibling_cpu_id[ht_id]` for every sibling discovered; this assumes sysfs sibling count cannot exceed the fixed array size implied by `MAX_HT_ID`.
- `topology_probe()` loops to `CPU_SUBSET_MAXCPUS` when building `cpu_allowed_set`, but the allocated CPU sets are sized from `topo.max_cpu_num + 1`. This relies on `CPU_SUBSET_MAXCPUS` not exceeding the effective allocated set in a way that makes `CPU_SET_S()` unsafe.
- `sched_setaffinity()` in `topology_probe()` is not checked for failure, so later logic may believe the process is constrained when the kernel rejected the request.
- `parse_add_command_msr()` mutates `optarg` in-place by replacing commas with NUL bytes. This is compatible with current parsing but means the original command text is not preserved after parsing.
- `parse_add_command_msr()` treats `msr_num == 0` as absent unless a sysfs path or perf event is supplied, so a real request for MSR 0 cannot be represented through this path.
- `add_counter()` increments `sys.added_*_counters` before allocating a new counter and does not decrement on later failures; duplicate counters bypass the limit but can accumulate multiple sysfs paths under the same named counter.
- `pmt_mmio_open()` has a `goto loop_cleanup_and_break` path that calls `close(fd_pmt)` even when `openat(..., "telem")` failed and `fd_pmt` may not have been initialized in the current iteration.
- PMT mapped regions are never unmapped in this chunk, and the linked list insertion uses both `new_pmt->next = pmt_mmios` and later `last->next = new_pmt`, which requires careful cross-checking with intended list ordering and previous global list preservation.
- `pmt_add_guid()` advances by `seq` through the global linked list without checking that subsequent nodes have the same GUID, relying on `pmt_mmio_open()` returning a contiguous list for one GUID and existing global list ordering.
- `pmt_parse_from_path()` continues after some per-entry parse/stat failures without closing `fd_telem_dir`, which can leak descriptors during malformed telemetry directory scans.
- `parse_add_command_pmt()` leaves several unsigned locals uninitialized until their `has_*` flags are validated; the checks protect normal use, but error-message paths that print `guid` with `direct_path && has_guid` rely on parsed state.
- `cmdline()` sets `errno = 0` after `strtoul()` for `-n` and `-N`, so conversion errors that set `errno` before assignment are not detected. Only zero values are reliably rejected.
- `probe_cpuidle_residency()` declares and updates `min_state`/`max_state` but does not use them after the loop.
- `probe_cpuidle_counts()` initializes `max_state` to 0 and `min_state` to 1024 but never updates either, so chunk-local logic appears to suppress `below` for state 0 rather than for the deepest state and never suppresses `above` for the shallowest discovered state. This may be intentional only if another chunk changes assumptions, but no such update is visible here.
- `main()` moves the process to the root cgroup opportunistically and ignores open failure, but prints only write failure. This affects cgroup CPU effective set behavior later in topology probing.

## Unresolved Cross-Chunk References

- Lines 9401-9442 contain the start of `perf_l2_init()`. This chunk starts at the failure path for P-core L2 hit counter opening, so the setup conditions, non-hybrid path, and first P-core open are outside the requested range.
- The structures and constants for CPU topology, counter storage, BIC names, PMT GUIDs, PMT bit extraction, perf PMU types, and command-line deferred lists are defined before this chunk.
- The functions that actually read and format the user-added MSR, perf, sysfs, and PMT counters are outside this range; this chunk mostly registers and opens those sources.
- `pmt_diriter_*` and `pmt_counter_resize()` are defined earlier and are necessary to validate PMT directory ordering, resize semantics, and cleanup behavior.
- `turbostat_loop()`, `msr_sum_record()`, `get_counters()`, `delta_platform()`, `compute_average()`, and output flushing are external to this range but form the runtime path selected by `main()`.
- It is not visible in this chunk whether global allocations from topology and PMT setup are released during program exit or runtime reinitialization.
- It is not visible whether the cpuidle `min_state`/`max_state` behavior in `probe_cpuidle_counts()` is corrected elsewhere or is a local bug in this version.
