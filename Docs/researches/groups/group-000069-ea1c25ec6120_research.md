## `sources/bcc/libbpf-tools/runqlat.bpf.c`
Purpose: eBPF side of `runqlat`, measuring scheduler run-queue latency from wakeup/enqueue to actual execution and accumulating it into log2 histograms.

Important symbols/configuration:
- `filter_cg`, `targ_per_process`, `targ_per_thread`, `targ_per_pidns`, `targ_ms`, `targ_tgid` are userspace-populated `rodata` controls.
- `cgroup_map` holds one target cgroup for optional filtering.
- `start` maps `pid -> enqueue timestamp(ns)`.
- `hists` maps a histogram key to `struct hist`; key is `tgid`, `pid`, pid namespace inode, or `-1`/`0xffffffff` for global aggregation.
- `trace_enqueue()` records enqueue time.
- `handle_switch()` computes latency, chooses histogram key, converts to us/ms, bins via `log2l()`, and deletes the `start` entry.
- `pid_namespace()` derives pid namespace inode from `task->thread_pid->numbers[level].ns->inum`.

Dependencies:
- CO-RE/vmlinux access through `BPF_CORE_READ`, `bpf_core_read`.
- Helper headers: `bits.bpf.h` for `log2l`, `maps.bpf.h`, `core_fixes.bpf.h` for `get_task_state()` compatibility, and shared ABI in `runqlat.h`.

Integration role:
- Loaded by `runqlat.c` via the generated skeleton.
- Supports both `tp_btf/*` and `raw_tp/*` variants; userspace disables one set depending on kernel support.

Risks:
- `start` is bounded (`MAX_ENTRIES=10240`); heavy churn can drop timestamps.
- Repeated wakeups for the same PID overwrite the prior timestamp.
- Cgroup filtering uses `bpf_current_task_under_cgroup()` at trace time; filtering is tied to the current task context, not an explicit target-task cgroup lookup.
- Aggregate mode uses unsigned key `0xffffffff`; userspace must handle that sentinel consistently.

Study notes:
- This is a standard enqueue/switch delta pattern.
- The `prev` task is re-enqueued on involuntary context switch only when `get_task_state(prev) == TASK_RUNNING`, matching runnable-task latency semantics.

## `sources/bcc/libbpf-tools/runqlat.c`
Purpose: CLI/front-end for `runqlat`; parses options, configures the BPF program, attaches tracepoints, and prints/deletes histograms on an interval.

Important symbols/configuration:
- `struct env` controls interval/count, PID filter, units, grouping mode, timestamping, verbosity, and cgroup mode.
- `parse_arg()` enforces mutual exclusion only later in `main()` for `-P`, `-L`, `--pidnss`.
- `print_log2_hists()` iterates `hists`, prints per-key headers when requested, then deletes all map entries to reset the interval.
- `probe_tp_btf("sched_wakeup")` selects BTF tracepoints vs raw tracepoints.
- `obj->rodata->...` wires all runtime filters into the BPF object before load.

Dependencies:
- `runqlat.skel.h` generated skeleton.
- `trace_helpers.h` for `probe_tp_btf()`, `print_log2_hist()`, `str_timestamp()`.
- libbpf APIs for open/load/attach and map access.

Integration role:
- Owns feature negotiation with the kernel and cgroup map population.
- Converts the BPF-side histogram map into human-readable output.

Risks:
- Histogram cleanup happens by deleting map keys after printing; concurrent updates during iteration can race with interval boundaries.
- Error messages contain minor typos (`"invalid internal"`, `"cann't"`), which can hinder polish but not behavior.
- `open()` failure for cgroup path prints without newline and exits through common cleanup.
- Default `interval`/`times` are very large sentinel values rather than “run forever” flags.

Study notes:
- The BPF program uses map-based histograms rather than mmap’d BSS, unlike `runqlen`.
- The cgroup path is passed as an FD in `cgroup_map[0]`, a common libbpf-tools pattern.

## `sources/bcc/libbpf-tools/runqlat.h`
Purpose: shared ABI header between userspace and eBPF for run-queue latency histograms.

Important symbols/configuration:
- `TASK_COMM_LEN` fixed at 16, matching kernel task comm size.
- `MAX_SLOTS` is 26, defining the log2 histogram width.
- `struct hist` contains `slots[MAX_SLOTS]` and a cached `comm`.

Dependencies:
- Uses fixed-width BPF-friendly types (`__u32`).

Integration role:
- Included by both `runqlat.bpf.c` and `runqlat.c`; layout must stay stable for map value decoding.

Risks:
- Histogram capacity is fixed; latencies above the top bucket collapse into the last slot.
- `comm` is only a label snapshot, not a stable identity.

Study notes:
- The structure is intentionally minimal because it is used as a BPF map value.

## `sources/bcc/libbpf-tools/runqlen.bpf.c`
Purpose: eBPF sampler for scheduler run-queue length, triggered by a perf event rather than tracepoints.

Important symbols/configuration:
- `targ_per_cpu` switches between one shared histogram and per-CPU histograms.
- `targ_host` chooses between host `rq->nr_running` and a helper-based cgroup-aware count from `cfs_rq`.
- `struct hist hists[MAX_CPU_NR] = {};` is global BSS data, mmap’d by userspace.
- `do_sample()` reads current task, derives queue length, subtracts one running task if present, bins the result, and increments either atomically or directly.

Dependencies:
- `core_fixes.bpf.h` provides `cfs_rq_get_nr_running_or_nr_queued()` compatibility logic.
- `runqlen.h` supplies histogram shape and `MAX_CPU_NR`.

Integration role:
- Attached to software perf events by `runqlen.c`; userspace periodically reads and zeroes the BSS histograms.

Risks:
- Hard upper bound `MAX_CPU_NR=128`; larger systems are rejected in userspace.
- Non-`per_cpu` mode relies on `__sync_fetch_and_add` for shared updates; `per_cpu` mode assumes each CPU writes only its own histogram slot.
- Queue length is capped into the last bucket, hiding very large run queues.

Study notes:
- The `slot--` adjustment makes the histogram represent queued work excluding the currently running task, so `0` means idle and `1` means exactly one running task.

## `sources/bcc/libbpf-tools/runqlen.c`
Purpose: CLI/front-end for `runqlen`; sets up periodic perf-event sampling, reads mmap’d BSS histograms, and renders either queue-length histograms or queue-occupancy percentages.

Important symbols/configuration:
- `struct env` controls per-CPU output, occupancy mode, timestamps, host mode, sample frequency, verbosity.
- `open_and_attach_perf_event()` opens one `PERF_COUNT_SW_CPU_CLOCK` event per CPU and attaches `do_sample`.
- `ensure_core_btf()`/`cleanup_core_btf()` prepare CO-RE BTF for the object.
- `print_runq_occupancy()` collapses histogram slot 0 as idle and slots 1..N as queued.
- `print_linear_hists()` prints and clears one histogram per interval.

Dependencies:
- `runqlen.skel.h` generated skeleton.
- `btf_helpers.h` for CO-RE BTF setup.
- `trace_helpers.h` for `print_linear_hist()` and timestamps.
- libbpf plus `perf_event_open` syscall.

Integration role:
- Bridges kernel sampling to userspace presentation; unlike `runqlat`, it relies on mmap’d `.bss` instead of explicit map iteration.

Risks:
- Requires kernel support for mmap’ing BPF global data; code explicitly rejects older kernels when `obj->bss` is unavailable.
- Frequency configuration uses `perf_event_attr` with `.freq = 1` and `.sample_period = freq`; this relies on the kernel union field layout for sample frequency semantics.
- Offline CPUs are skipped silently except for non-`ENODEV` errors.
- The `max` macro is GNU-extension style and type-checks with address comparison.

Study notes:
- This tool samples state periodically, so it is statistical rather than event-exact.
- The userspace reset path is simple: copy `bss->hists[i]`, then assign `zero`.

## `sources/bcc/libbpf-tools/runqlen.h`
Purpose: shared ABI/constants for `runqlen`.

Important symbols/configuration:
- `MAX_CPU_NR` is fixed at 128.
- `MAX_SLOTS` is 32 for linear queue-length buckets.
- `struct hist` contains only `slots[MAX_SLOTS]`.

Dependencies:
- Uses BPF-compatible integer types.

Integration role:
- Included by both BPF and userspace sides; defines the mmap’d BSS layout.

Risks:
- `MAX_CPU_NR` is a compile-time scalability limit that userspace enforces.
- No metadata is stored with histograms, so userspace must know whether index `i` is global or per-CPU.

Study notes:
- Simpler than `runqlat.h` because run queue length histograms do not need a `comm` label.

## `sources/bcc/libbpf-tools/runqslower.bpf.c`
Purpose: eBPF tracer for individual high-latency run-queue events; emits one perf-buffer event per task whose queue delay exceeds a threshold.

Important symbols/configuration:
- `targ_comm`, `filter_comm`, `min_us`, `targ_pid`, `targ_tgid` are `rodata` filters.
- `start` stores enqueue timestamps by PID.
- `events` is a `BPF_MAP_TYPE_PERF_EVENT_ARRAY` used for streaming `struct event`.
- `comm_allowed()` implements prefix matching against `targ_comm`.
- `trace_enqueue()` filters by TGID, PID, and command prefix before recording enqueue time.
- `handle_switch()` re-enqueues `prev` if it stayed runnable, calculates `delta_us` for `next`, fills `struct event`, and emits it.

Dependencies:
- `runqslower.h` for emitted event layout.
- `core_fixes.bpf.h` for `get_task_state()`.
- CO-RE task field access via `BPF_CORE_READ` and `BPF_CORE_READ_STR_INTO`.

Integration role:
- Loaded by `runqslower.c`; supports both BTF and raw tracepoints just like `runqlat`.

Risks:
- If `min_us && delta_us <= min_us`, the function returns before deleting the `start` entry; that can leave stale timestamps and grow map occupancy until a later switch/delete for the same PID.
- `start` is capped at 10240 entries; overload can lose events.
- Command filtering is prefix-based and truncates to `TASK_COMM_LEN`, so similarly prefixed commands are indistinguishable.
- `preempt` is unused; semantics depend only on runnable state and switch timing.

Study notes:
- This is the “slow-path event stream” counterpart to `runqlat`’s aggregated histogram model.
- The event includes both current and previous task identity so userspace can optionally print scheduler handoff context.

## `sources/bcc/libbpf-tools/runqslower.c`
Purpose: CLI/front-end for `runqslower`; configures filters, attaches the BPF program, and prints perf-buffer events live.

Important symbols/configuration:
- `struct env` supports TGID filter (`-p`), TID filter (`-t`), comm-prefix filter (`-c`), minimum latency, previous-task display, and verbosity.
- `parse_arg()` validates positive PID/TID/min_us and warns when `comm` exceeds `TASK_COMM_LEN - 1`.
- `handle_event()` copies perf-buffer payload into a local `struct event` before printing, avoiding alignment assumptions.
- `handle_lost_events()` reports perf-buffer loss.
- `perf_buffer__new(..., 64, ...)` creates the streaming channel.

Dependencies:
- `runqslower.skel.h` generated skeleton.
- `trace_helpers.h` for timestamps and `probe_tp_btf()`.
- libbpf perf-buffer APIs.

Integration role:
- Feeds userspace filter values into BPF `rodata`.
- Negotiates between BTF tracepoints and raw tracepoints.
- Renders per-event latency records rather than interval summaries.

Risks:
- `env.comm = strdup(arg)` is never freed; benign for a short-lived CLI but still a leak.
- Lossy perf-buffer delivery is possible under load; only reported after the fact.
- Filtering by `-p` sets `targ_tgid`, while `-t` sets `targ_pid`; combined semantics depend entirely on the BPF-side checks.

Study notes:
- Output format is intentionally flat and grep-friendly.
- The timestamp is produced in userspace at receive time, not taken from the kernel event.

## `sources/bcc/libbpf-tools/runqslower.h`
Purpose: shared event ABI for `runqslower`.

Important symbols/configuration:
- `TASK_COMM_LEN` fixed at 16.
- `struct event` contains current task name, previous task name, latency in microseconds, current PID, and previous PID.

Dependencies:
- Must stay layout-compatible between BPF producer and userspace consumer.

Integration role:
- Defines the perf-buffer payload copied in `handle_event()` and filled in `runqslower.bpf.c`.

Risks:
- Uses fixed-size `comm` buffers, so names are truncated to kernel task-comm length.
- `pid_t` layout must match on both sides of the build.

Study notes:
- This header is pure ABI surface; any field reorder would break perf-event decoding.
