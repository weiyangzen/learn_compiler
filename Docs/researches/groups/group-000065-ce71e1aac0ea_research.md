## `sources/bcc/libbpf-tools/bashreadline.bpf.c`
- Purpose/role: CO-RE BPF uretprobe that captures the returned line from `readline` and emits `{pid,str}` records for userspace.
- Key points: `events` is a perf-event array; `BPF_URETPROBE(printret, const void *ret)` filters strictly on `comm == "bash"` and uses `bpf_probe_read_user_str` into `struct str_t`. Risks/study notes: hard-coded bash-name filter misses other shells/process names, `MAX_LINE_SIZE` truncates commands, and userspace must attach this section to the right readline symbol.

## `sources/bcc/libbpf-tools/bashreadline.c`
- Purpose/role: CLI loader/attacher for `bashreadline.bpf.c`; discovers where `readline` lives, loads the skeleton, attaches a uprobe, and prints timestamp/PID/command lines.
- Key points: important flow is `parse_arg` -> `find_readline_so`/`find_readline_function_name` -> `ensure_core_btf` -> `bashreadline_bpf__load` -> `bpf_program__attach_uprobe` -> perf-buffer polling. Dependencies are libbpf, `btf_helpers`, `trace_helpers`, and ELF/uprobe helpers; risks/study notes are reliance on `ldd /bin/bash`, symbol-name heuristics (`readline` vs `readline_internal_teardown`), and command-path assumptions (`/bin/bash`, shared library layout).

## `sources/bcc/libbpf-tools/bashreadline.h`
- Purpose/role: shared BPF/userspace event ABI for bash command capture.
- Key points: `MAX_LINE_SIZE` bounds copied command text; `struct str_t { __u32 pid; char str[MAX_LINE_SIZE]; }` must stay layout-compatible across kernel/userspace. Study note: any size change alters perf-event payload expectations in both probe and printer.

## `sources/bcc/libbpf-tools/bindsnoop.bpf.c`
- Purpose/role: traces IPv4/IPv6 bind paths and emits bind metadata, including socket options and bound address/port.
- Key points: maps are `cgroup_map` for filtering, `sockets` keyed by TID to carry the `struct socket *` across entry/exit, `ports` for port filters, and `events` for output; `probe_exit` assembles `struct bind_event` using CO-RE reads plus `core_fixes.bpf.h` helpers for `inet_sock` bitfields. Risks/study notes: state is keyed by TID and cleaned on exit, so missed exits or map pressure can drop events; behavior depends on kernel field compatibility for bind flags and address storage.

## `sources/bcc/libbpf-tools/bindsnoop.c`
- Purpose/role: userspace CLI for bind tracing, wiring argv filters into rodata/maps and printing decoded bind events.
- Key points: `obj->rodata` carries `filter_cg`, `target_pid`, `ignore_errors`, and `filter_by_port`; cgroup FD and selected ports are pushed into BPF maps before `bindsnoop_bpf__attach`. Risks/study notes: port parsing mutates/tokenizes user input with `strtok`, port validation is minimal, and output semantics depend on userspace decoding of `opts`, protocol, and IPv4/IPv6 address width.

## `sources/bcc/libbpf-tools/bindsnoop.h`
- Purpose/role: defines the bind event ABI and compact socket-option bit packing.
- Key points: `struct bind_event` carries address bytes, timestamps, PID, interface, port, proto, opts bitmask, version, and comm; `union bind_options` defines the `freebind/transparent/bind_address_no_port/reuseaddress/reuseport` layout. Study note: userspace assumes the exact `opts` bit ordering when rendering `F/T/N/R/r`.

## `sources/bcc/libbpf-tools/biolatency.bpf.c`
- Purpose/role: measures block I/O latency and accumulates log2 histograms, optionally per disk or per `cmd_flags`.
- Key points: `start` maps `struct request * -> start timestamp`, `hists` maps `struct hist_key -> struct hist`, and `trace_rq_start`/`handle_block_rq_complete` implement the timing window; it supports both `tp_btf/*` and `raw_tp/*` tracepoints and uses `core_fixes.bpf.h` for `get_disk`. Risks/study notes: correctness depends on matching request lifecycle events, `targ_single` selects old/new tracepoint ABI, and queued-time semantics change when `targ_queued` skips issue-side recording under elevators.

## `sources/bcc/libbpf-tools/biolatency.c`
- Purpose/role: configures filters/mode flags, chooses tracepoint flavor, attaches the BPF program, then periodically prints and clears histograms.
- Key points: `env` controls disk/cgroup/timestamp/queued/per-disk/per-flag/milliseconds modes; `has_block_rq_issue_single_arg()` inspects vmlinux BTF to adapt to kernel tracepoint prototypes. Risks/study notes: histogram interpretation depends on `print_log2_hists` consuming and deleting map entries every interval, and tracepoint autoload logic is sensitive to `probe_tp_btf("block_rq_insert")` behavior.

## `sources/bcc/libbpf-tools/biolatency.h`
- Purpose/role: shared histogram key/value definitions for block-latency aggregation.
- Key points: `struct hist_key` holds `cmd_flags` and device ID; `struct hist` is a fixed `MAX_SLOTS` log2 histogram; `MKDEV` encodes `(major,minor)`. Study note: device encoding is reused across multiple block tools, so consumers must treat `dev` as packed major/minor, not raw kernel `dev_t`.

## `sources/bcc/libbpf-tools/biopattern.bpf.c`
- Purpose/role: classifies block completions as sequential vs random and counts bytes per device.
- Key points: `counters` is keyed by device ID and stores `last_sector`, `bytes`, `sequential`, `random`; the tracepoint handler switches between `trace_event_raw_block_rq_completion___x` and `..._complete___x` via `has_block_rq_completion()`. Risks/study notes: “sequential” is inferred from exact sector continuity (`last_sector == sector`), so merged/reordered I/O patterns can skew the simple classification.

## `sources/bcc/libbpf-tools/biopattern.c`
- Purpose/role: loads the per-device pattern counter program, applies optional disk filtering, and prints periodic `%RND/%SEQ/COUNT/KBYTES` summaries.
- Key points: it depends on `ensure_core_btf`, `partitions__load`, and `trace_helpers` partition lookups; `print_map` walks and deletes BPF counters after each report. Risks/study notes: summaries are interval-local because maps are cleared, and disk-name validation is entirely driven by the visible partition table snapshot.

## `sources/bcc/libbpf-tools/biopattern.h`
- Purpose/role: shared per-device counter ABI for the biopattern tool.
- Key points: `struct counter` stores `last_sector`, total `bytes`, and random/sequential counters; `DISK_NAME_LEN` bounds userspace disk-name input. Study note: the BPF map stores mutable in-place counters, so field widths matter for wraparound/atomic update behavior.

## `sources/bcc/libbpf-tools/biosnoop.bpf.c`
- Purpose/role: traces block I/O latency events end-to-end, optionally including queued time and device/cgroup/min-latency filtering.
- Key points: `infobyreq` caches `{pid,comm}` per request, `start` caches insert/issue timestamps plus device, and `events` emits final `struct event`; it hooks multiple start points (`blk_account_io_start`, `block_io_start`, merge bio) plus request issue/complete. Risks/study notes: lifecycle stitching is kernel-version dependent (`LINUX_KERNEL_VERSION` gates tracepoint argument layout), and missing entry probes degrade queued-time accuracy or force placeholder values.

## `sources/bcc/libbpf-tools/biosnoop.c`
- Purpose/role: selects the right kernel hooks, loads partitions/kallsyms, configures filters, and prints live per-I/O rows with optional timestamps and queued delay.
- Key points: userspace toggles between `block_io_start` tracepoint and `blk_account_io_start` fentry attach, and disables unavailable merge-bio probes via `ksyms__get_symbol`; `handle_event` decodes `cmd_flags` into RWBS strings and device names. Risks/study notes: timestamp mode uses userspace `clock_gettime` instead of kernel boot time for compatibility, and output meaning changes with `-Q` because `qdelta` may be `-1` if insert was missed.

## `sources/bcc/libbpf-tools/biosnoop.h`
- Purpose/role: event ABI for live block-I/O tracing.
- Key points: `struct event` carries comm, latency, queued latency, timestamp, sector, byte length, PID, `cmd_flags`, and packed device ID; `RWBS_LEN` bounds the userspace-rendered flag string. Study note: the raw event carries flags/device numerically, so almost all human meaning is added in userspace formatting.

## `sources/bcc/libbpf-tools/biostacks.bpf.c`
- Purpose/role: captures initiating kernel stacks for block I/O and builds latency histograms keyed by `{pid,comm,dev,stack}`.
- Key points: `rqinfos` maps requests to `internal_rqinfo { start_ts, rqinfo }`, `hists` maps `struct rqinfo -> struct hist`, and `trace_start` stores stack traces via `bpf_get_stack`. Risks/study notes: key cardinality can explode because stack contents are part of the hash key, and stack capture size/availability directly affects aggregation quality.

## `sources/bcc/libbpf-tools/biostacks.c`
- Purpose/role: userspace front-end that selects tracepoint vs fentry hooks, resolves kernel symbols, waits for a duration/interrupt, then dumps histograms plus initiating stacks.
- Key points: `print_map` walks `obj->maps.hists`, maps `dev` to partition names, resolves kernel IPs with `ksyms__map_addr`, and prints a histogram per unique `rqinfo` key. Risks/study notes: default `env.duration = -1` effectively means “sleep until interrupted”, and the BPF side’s stack-key cardinality can make post-processing expensive.

## `sources/bcc/libbpf-tools/biostacks.h`
- Purpose/role: shared key/value layout for stack-attributed block-latency histograms.
- Key points: `struct rqinfo` includes PID, kernel stack size, fixed stack array, comm, and device; `struct hist` is a `MAX_SLOTS` log2 histogram. Study note: because `rqinfo` is the map key, any change to stack depth or ordering changes aggregation identity.

## `sources/bcc/libbpf-tools/biotop.bpf.c`
- Purpose/role: aggregates block I/O totals by process, device, and read/write direction to support a “top” view.
- Key points: `start` stores start timestamp and data length per request, `whobyreq` stores `{pid,name}`, and `counts` aggregates `struct val_t` by `struct info_t`; `trace_start` and `trace_done` wrap the request lifetime. Risks/study notes: PID filtering is checked both at request start and completion, so mismatched producer/completer context can drop attribution, and aggregation depends on `get_disk(req)` succeeding.

## `sources/bcc/libbpf-tools/biotop.c`
- Purpose/role: periodically drains the `counts` map, sorts rows, and prints per-process block I/O summaries.
- Key points: important helpers are the dynamic `vector` of `/proc/diskstats` entries, `dump_hash(... lookup_and_delete=true)` via `map_helpers.h`, and sort modes `ALL/IO/BYTES/TIME`; hook selection switches between block tracepoints and kprobe variants depending on kernel support. Risks/study notes: sort comparators subtract 64-bit counters into `int`, which can overflow, and disk-name resolution is best-effort from a snapshot of `/proc/diskstats`.

## `sources/bcc/libbpf-tools/biotop.h`
- Purpose/role: shared ABI for per-request state and aggregated per-row statistics in biotop.
- Key points: `start_req_t` stores timestamp/data length, `who_t` stores PID/comm, `info_t` is the aggregation key, and `val_t` stores bytes, total microseconds, and I/O count. Study note: `rwflag` is derived from request op bits and is part of the key, so reads and writes aggregate separately.

## `sources/bcc/libbpf-tools/bitesize.bpf.c`
- Purpose/role: builds per-comm histograms of block request sizes, optionally filtered by device and process name prefix.
- Key points: `comm_allowed` compares current comm against rodata `targ_comm`; `trace_rq_issue` uses `get_disk(rq)` for device filtering and buckets `rq->__data_len / 1024` via `log2l`. Risks/study notes: direct `rq->__data_len` access assumes visible request layout, comm filtering is prefix-based rather than exact-length aware, and aggregation is only by comm, not PID.

## `sources/bcc/libbpf-tools/bitesize.c`
- Purpose/role: configures comm/device filters, loads the request-size histogram program, and prints per-process histograms periodically.
- Key points: disk selection is resolved through `partitions__get_by_name`; `print_log2_hists` iterates map keys by `hist_key.comm`, prints, and deletes entries after each interval. Risks/study notes: userspace copies `env.comm` into rodata with `strncpy`, so filter behavior is bounded by `TASK_COMM_LEN`, and map clearing makes each report interval-local.

## `sources/bcc/libbpf-tools/bitesize.h`
- Purpose/role: shared histogram-key ABI for request-size distribution.
- Key points: `struct hist_key` is only a fixed-size `comm`; `struct hist` is a `MAX_SLOTS` array; device macros are present for BPF-side filtering. Study note: since the key omits PID/device, userspace section titles (“Process Name”) are really comm-based aggregations.

## `sources/bcc/libbpf-tools/bits.bpf.h`
- Purpose/role: small BPF-side utility header for one-time reads/writes and log2 bucket calculations.
- Key points: `READ_ONCE`/`WRITE_ONCE` macros and `log2`/`log2l` are reused across multiple histogram tools. Study note: the bucket math here defines the histogram shape for latency/size/frequency tools, so any change affects cross-tool comparability.

## `sources/bcc/libbpf-tools/blk_types.h`
- Purpose/role: local copy of block-layer request op/flag definitions used by userspace printers and filters.
- Key points: it defines `REQ_OP_*`, `REQ_*` flag masks, and `REQ_OP_MASK` independently of kernel headers, avoiding runtime kernel-header dependence. Risks/study notes: this file is an ABI shim; drift from kernel semantics would mislabel flags/ops in output even if probes still run.

## `sources/bcc/libbpf-tools/btf_helpers.c`
- Purpose/role: fallback machinery to supply a custom vmlinux BTF file when the host lacks native BTF, by unpacking an embedded tar.gz bundle.
- Key points: `ensure_core_btf()` checks `vmlinux_btf_exists()`, reads `/etc/os-release` + `uname`, inflates `_binary_min_core_btfs_tar_gz_*`, finds `./ID/VERSION/ARCH/KERNEL.btf` in a tar stream, writes it to a temp file, and sets `opts->btf_custom_path`; `cleanup_core_btf()` unlinks/frees it. Risks/study notes: temp-file and embedded-archive handling is brittle, and the visible code unconditionally calls `fclose(dst)` in cleanup, which is unsafe when `fdopen` never succeeded.

## `sources/bcc/libbpf-tools/btf_helpers.h`
- Purpose/role: public interface for BTF fallback setup/cleanup.
- Key points: only exposes `ensure_core_btf(struct bpf_object_open_opts *)` and `cleanup_core_btf(...)`; integration is via libbpf open options. Study note: callers must use the same `open_opts` object through load/destroy so cleanup can remove the temp BTF path.

## `sources/bcc/libbpf-tools/cachestat.bpf.c`
- Purpose/role: counts page-cache hits/misses/dirties using whichever kernel hooks are available, storing counters in BSS globals.
- Key points: globals `total`, `misses`, and `mbd` are incremented/decremented from fentry, kprobe, and writeback tracepoint variants; there are no explicit maps beyond default BSS handling. Risks/study notes: the algorithm estimates cache hits indirectly, so negative/intermediate counters are possible and must be normalized in userspace.

## `sources/bcc/libbpf-tools/cachestat.c`
- Purpose/role: chooses the appropriate attach points for cache accounting, loads the BPF object, periodically atomically drains BSS counters, and combines them with `/proc/meminfo`.
- Key points: it dynamically resolves `account_page_dirtied` vs `folio_account_dirtied` vs writeback tracepoints, and requires BPF map memory-mapping (`obj->bss`) to read/reset counters in place. Risks/study notes: hit ratio is reconstructed heuristically (`hits = total - misses` with clamping), so userspace math is part of tool semantics, not just presentation.

## `sources/bcc/libbpf-tools/capable.bpf.c`
- Purpose/role: traces `cap_capable()` checks, optionally filters by cgroup/PID, records uniqueness, and can capture kernel/user stack IDs.
- Key points: `start` carries entry args across kprobe/kretprobe, `events` emits `struct cap_event`, `stackmap` stores stack traces, `info` stores stack-linked event metadata keyed by `struct key_t`, and `seen` suppresses duplicates by capability plus PID/cgroup. Risks/study notes: uniqueness behavior depends on `enum uniqueness`, stack capture is optional but high-cardinality, and old/new kernel capability-option semantics are explicitly split by `LINUX_KERNEL_VERSION`.

## `sources/bcc/libbpf-tools/capable.c`
- Purpose/role: CLI and renderer for capability checks, including optional extra fields and symbolized stack traces.
- Key points: it maps `-u pid|cgroup` to `enum uniqueness`, sizes the stack-trace map before load, creates `ksyms`/`syms_cache`, polls perf events, and prints stacks by walking the BPF `info` and `stackmap` maps. Risks/study notes: `print_map()` walks the whole `info` map for every event and never deletes entries, so stack output can repeat/grow unbounded; stack-depth/storage tuning materially affects memory use and output fidelity.

## `sources/bcc/libbpf-tools/capable.h`
- Purpose/role: shared event and stack-key ABI for the capability tracer.
- Key points: `struct cap_event` holds PID/cap/TID/UID/audit/insetid/ret/comm, `struct key_t` ties a PID/TID pair to user/kernel stack IDs, and `enum uniqueness` defines deduplication modes. Study note: field naming is slightly nonstandard (`tgid` stored as `gid_t`), so consumers should trust layout, not semantic type names.

## `sources/bcc/libbpf-tools/compat.bpf.h`
- Purpose/role: BPF-side compatibility layer that abstracts ring buffer vs perf-event output behind one API.
- Key points: defines a per-CPU `heap` scratch buffer and `events` ringbuf; `reserve_buf()` chooses ringbuf when `struct bpf_ringbuf` exists, else falls back to the heap, and `submit_buf()` either `bpf_ringbuf_submit`s or calls `bpf_perf_event_output`. Risks/study notes: callers must use the paired userspace wrapper and size outputs within `MAX_EVENT_SIZE`, or the perf/ringbuf fallback will diverge.

## `sources/bcc/libbpf-tools/compat.c`
- Purpose/role: userspace wrapper that normalizes polling/consumption over perf buffers and ring buffers.
- Key points: `bpf_buffer__new` probes ringbuf support and mutates map definitions before load (`heap` disabled for ringbuf, `events` rewritten to perf-event array otherwise); `bpf_buffer__open/poll/free` dispatch to libbpf perf/ring APIs. Risks/study notes: this wrapper is only safe when called before BPF object load, and callers must preserve the `events`/`heap` map contract expected by `compat.bpf.h`.

## `sources/bcc/libbpf-tools/compat.h`
- Purpose/role: public declarations for the compat buffer wrapper plus a local `libbpf_reallocarray` fallback.
- Key points: defines callback types, `POLL_TIMEOUT_MS`, buffer API prototypes, and overflow-safe array reallocation. Study note: this header is the shared contract for tools like `filelife` that want ringbuf when possible but perf-buffer fallback on older kernels.

## `sources/bcc/libbpf-tools/core_fixes.bpf.h`
- Purpose/role: CO-RE compatibility shim for kernel field/type/API drift across many subsystems.
- Key points: notable helpers include `get_task_state`, `get_gendisk`, `has_block_rq_completion`, `get_disk`, `renamedata_has_*`, `has_kfree/has_kmem_alloc*`, `get_sock_ident`, `get_inet_sock_*`, and `cfs_rq_get_nr_running_or_nr_queued`; each is backed by minimal preserve-access-index shadow structs. Study note: this header is central integration glue for many probes, so understanding its compatibility branches is prerequisite to understanding why the individual tools can target multiple kernel generations.

## `sources/bcc/libbpf-tools/cpudist.bpf.c`
- Purpose/role: builds on-CPU or off-CPU time histograms per task/process/thread from scheduler switches.
- Key points: `start` stores last timestamp per PID, `hists` aggregates by chosen ID (`-1`, TGID, or TID), and `handle_switch` flips behavior based on `targ_offcpu`; `get_task_state()` from `core_fixes.bpf.h` is used to recognize runnable preempted tasks for on-CPU timing. Risks/study notes: histogram identity depends on runtime mode flags, and cross-task timing correctness relies on consistent `sched_switch` delivery.

## `sources/bcc/libbpf-tools/cpudist.c`
- Purpose/role: configures mode flags/map sizes, chooses raw tracepoint vs BTF tracepoint attach, and prints per-interval CPU time histograms.
- Key points: userspace sets `obj->rodata` for cgroup/process/thread/offcpu/ms/PID filtering, sizes `start`/`hists` from `/proc/sys/kernel/pid_max`, and clears histograms after each print via `print_log2_hists`. Risks/study notes: per-process/thread modes can create very large hash maps, and the output is interval-scoped because entries are deleted after printing.

## `sources/bcc/libbpf-tools/cpudist.h`
- Purpose/role: shared histogram layout for CPU time distributions.
- Key points: `struct hist` combines `slots[MAX_SLOTS]` with a stored `comm` string used only when per-process/thread modes are enabled. Study note: the `comm` is initialized when a histogram key is first created, so later exec/rename changes are not retroactively reflected.

## `sources/bcc/libbpf-tools/cpufreq.bpf.c`
- Purpose/role: samples current CPU frequency system-wide and per process using a perf-event program plus a CPU-frequency tracepoint.
- Key points: `freqs_mhz[MAX_CPU_NR]` and `syswide` live in BSS, `hists` aggregates per-comm samples, `cpu_frequency` updates per-CPU MHz, and `do_sample` buckets `freq_mhz / HIST_STEP_SIZE`; `clamp_umax` is an inline verifier-friendly bounds clamp. Risks/study notes: sample quality depends on the host exposing scaling frequency data and on perf sampling frequency chosen by userspace.

## `sources/bcc/libbpf-tools/cpufreq.c`
- Purpose/role: opens perf events on each CPU, seeds the BSS frequency array from sysfs, loads/attaches the BPF programs, then prints linear histograms.
- Key points: `open_and_attach_perf_event()` attaches `obj->progs.do_sample` per CPU, `init_freqs_mhz()` reads `/sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq`, and `print_linear_hists()` prints per-comm plus `syswide` histograms. Risks/study notes: the tool assumes CPUFreq support and a bounded `MAX_CPU_NR`; without sysfs frequency files the tool fails even if BPF attaches.

## `sources/bcc/libbpf-tools/cpufreq.h`
- Purpose/role: shared constants and histogram key/value definitions for CPU-frequency sampling.
- Key points: `MAX_CPU_NR`, `MAX_SLOTS`, and `HIST_STEP_SIZE` shape both BPF memory layout and userspace reporting; `struct hkey` is just `comm`. Study note: the linear histogram’s 200 MHz step size is hard-coded here and in the BPF bucketing logic.

## `sources/bcc/libbpf-tools/drsnoop.bpf.c`
- Purpose/role: traces direct reclaim begin/end and emits reclaim latency plus reclaimed pages, with optional free-page snapshotting.
- Key points: `start` maps TID to `{ts,nr_free_pages}`, rodata filters are `targ_pid`, `targ_tgid`, and `vm_zone_stat_kaddr`, and both BTF/raw tracepoint versions dispatch into shared handlers. Risks/study notes: extended free-page reporting relies on userspace resolving `vm_zone_stat` and on kernel global layout compatibility.

## `sources/bcc/libbpf-tools/drsnoop.c`
- Purpose/role: configures PID/TID/duration/extended mode, resolves `vm_zone_stat` when needed, selects raw vs BTF tracepoints, and prints direct-reclaim events.
- Key points: extended mode loads kallsyms and passes `vm_zone_stat` address into rodata; `handle_event` converts reclaimed pages and optional free pages to readable columns. Risks/study notes: the extra free-memory column is only as accurate as the passed symbol address and page-size conversion.

## `sources/bcc/libbpf-tools/drsnoop.h`
- Purpose/role: event ABI for direct-reclaim notifications.
- Key points: `struct event` carries task, latency, reclaimed-page count, free-page snapshot, and thread PID. Study note: the userspace printer labels `pid` as TID in output, matching the BPF side’s per-thread keying.

## `sources/bcc/libbpf-tools/errno_helpers.c`
- Purpose/role: maps errno symbolic names to integer values, using a built-in x86_64 table or the external `errno(1)` utility.
- Key points: `errno_by_name_x86_64()` is a compile-time lookup table; `errno_by_name_dynamic()` shells out to `errno NAME` and parses `<name> <number> <description>`. Risks/study notes: the dynamic parser has a visible bug in its validation path (`number < 0` is checked before `number = val`), so non-x86_64 fallback cannot currently succeed as written.

## `sources/bcc/libbpf-tools/errno_helpers.h`
- Purpose/role: small public interface for errno name-to-number lookup.
- Key points: only exports `int errno_by_name(const char *errno_name);`. Study note: callers should expect architecture-dependent behavior because the implementation has a compiled x86_64 fast path and a shell-based fallback.

## `sources/bcc/libbpf-tools/execsnoop.bpf.c`
- Purpose/role: traces `execve` entry/exit, snapshots argv strings into a per-PID event buffer, and emits successful or optionally failed execs.
- Key points: `execs` hash carries in-progress `struct event` state keyed by thread PID, `events` is the perf-output channel, and `tracepoint__syscalls__sys_enter_execve` copies argv strings up to `max_args`/`FULL_MAX_ARGS_ARR`; exit-side fills retval/comm and emits `EVENT_SIZE(event)`. Risks/study notes: argument capture is bounded and truncatable, uses user-memory reads extensively, and depends on entry/exit pairing within one thread.

## `sources/bcc/libbpf-tools/execsnoop.c`
- Purpose/role: CLI for exec tracing with filters/formatting for time, UID, quoting, and substring matching.
- Key points: rodata carries `ignore_failed`, `targ_uid`, `max_args`, and cgroup filtering; `print_args()` reconstructs argv from the flattened NUL-separated buffer; `time_since_start()` provides relative time. Risks/study notes: both `-n` and `-l` filters are applied against `e->comm` in visible code, so the documented “arguments contains line” behavior is not actually implemented here.

## `sources/bcc/libbpf-tools/execsnoop.h`
- Purpose/role: shared ABI and sizing macros for exec event capture.
- Key points: `TOTAL_MAX_ARGS`, `ARGSIZE`, `FULL_MAX_ARGS_ARR`, `BASE_EVENT_SIZE`, and `EVENT_SIZE(e)` control how much argv data the BPF side can copy and how much userspace should read; `struct event` carries pid/ppid/uid/retval/arg metadata plus the flattened argv buffer. Study note: this header defines the payload ABI precisely; changing constants impacts verifier pressure, perf payload size, and userspace reconstruction logic.

## `sources/bcc/libbpf-tools/exitsnoop.bpf.c`
- Purpose/role: hooks `sched_process_exit` and emits process/thread exit metadata and lifetime.
- Key points: rodata controls cgroup/PID filtering, failed-only mode, and process-vs-thread mode; the handler reads `task->exit_code`, `task->start_time`, and parent TGID, then emits `struct event`. Risks/study notes: “failed” is defined purely as nonzero `exit_code`, and process mode drops thread exits by checking `pid != tid`.

## `sources/bcc/libbpf-tools/exitsnoop.c`
- Purpose/role: loads/attaches the exit tracer, applies filters, and prints live exit records with decoded signal/code semantics.
- Key points: it uses `ensure_core_btf`, fills rodata, optionally pushes a cgroup FD, and prints age from `exit_time - start_time`; signal decoding interprets low bits as signal/core-dump flags. Risks/study notes: age is based on kernel monotonic timestamps, and userspace output meaning differs between process mode and `-T` threaded mode.

## `sources/bcc/libbpf-tools/exitsnoop.h`
- Purpose/role: event ABI for process/thread exit tracing.
- Key points: `struct event` carries start/exit times, pid/tid/ppid, signal bits, exit code, and comm. Study note: userspace reconstructs “code N” vs “signal X” from the split `sig`/`exit_code` fields, so preserving that packing matters.

## `sources/bcc/libbpf-tools/filelife.bpf.c`
- Purpose/role: traces short-lived files by recording creation time and reporting lifetime when the file is later unlinked.
- Key points: `start` maps `struct dentry *` to `{ts,cwd_vfsmnt}`, `currevent` carries per-TID unlink context across kprobe/kretprobe, and events are emitted through the `compat.bpf.h` ringbuf/perf abstraction; `probe_create` is reached via `vfs_create`, `vfs_open` with `FMODE_CREATED`, or `security_inode_create`. Risks/study notes: dentry-pointer correlation is opportunistic, full-path reconstruction depends on `path_helpers.bpf.h`, and kernel signature drift for `vfs_create`/`vfs_unlink` is handled via `core_fixes` field probes.

## `sources/bcc/libbpf-tools/filelife.c`
- Purpose/role: userspace wrapper for file lifetime tracing, including optional full-path display and ringbuf/perf fallback.
- Key points: it uses `ensure_core_btf`, constructs a `bpf_buffer` from `events`+`heap`, sets rodata `targ_tgid/full_path`, optionally disables `security_inode_create`, and prints each event via `print_full_path` when requested. Risks/study notes: this tool depends on the compat buffer contract and on path-reconstruction helpers for full-path mode.

## `sources/bcc/libbpf-tools/filelife.h`
- Purpose/role: shared event ABI for file lifetime output.
- Key points: `struct event` contains a `struct full_path fname`, task name, lifetime in ns, and TGID; it includes `path_helpers.h`, so path encoding is delegated there. Study note: full-path rendering is not raw string-only; userspace interprets a structured `full_path` object.

## `sources/bcc/libbpf-tools/filetop.bpf.c`
- Purpose/role: accumulates per-file read/write counts and bytes, keyed by inode/device plus task identity.
- Key points: `entries` maps `struct file_id -> struct file_stat`; `probe_entry` filters by target PID and optionally regular files only, initializes filename/comm/type on first sight, then increments read or write counters from `vfs_read`/`vfs_write` kprobes. Risks/study notes: filename capture uses only the dentry basename, not full path, and key cardinality includes TID/PID so one inode can produce multiple rows.

## `sources/bcc/libbpf-tools/filetop.c`
- Purpose/role: periodically reads the file I/O hash map, sorts rows, prints a top-like table, then clears the map.
- Key points: rodata sets `target_pid` and `regular_file_only`; `print_stat` walks the map with `bpf_map_get_next_key`, copies values into a fixed local array, sorts by selected metric, prints, then deletes all entries. Risks/study notes: `values[OUTPUT_ROWS_LIMIT]` is a hard cap with no visible guard during collection, so a map containing more rows than the local buffer would overflow userspace memory.

## `sources/bcc/libbpf-tools/filetop.h`
- Purpose/role: shared key/value ABI for per-file statistics.
- Key points: `struct file_id` combines inode/dev/rdev with PID/TID; `struct file_stat` carries counts, byte totals, cached basename, comm, and a one-byte type marker. Study note: `PATH_MAX` here is only for the stored basename/path field size, not evidence of full-path capture.

## `sources/bcc/libbpf-tools/fsdist.bpf.c`
- Purpose/role: generic filesystem operation latency histogram engine, with dummy attachment section names patched to real FS functions by userspace.
- Key points: `starts` maps TID to entry timestamps, `hists[F_MAX_OP]` is a BSS array of histograms, `probe_entry`/`probe_return` handle timing and log2 bucketing, and both kprobe and fentry/fexit section sets are present under `dummy_*` names. Risks/study notes: correct behavior depends entirely on userspace attaching the dummy sections to the right filesystem functions and choosing an FS whose op table matches this enum.

## `sources/bcc/libbpf-tools/fsdist.c`
- Purpose/role: selects a filesystem/op mapping, chooses fentry vs manual kprobe attachment, loads the generic histogram program, and prints per-op latency histograms.
- Key points: `fs_configs[]` maps FS names to concrete read/write/open/fsync/getattr symbols; alias parsing lets symlinked names like `ext4dist` preselect the FS; `print_hists` consumes BSS histograms and resets them in place. Risks/study notes: support varies by filesystem because some ops are `NULL`, and attach success depends on module/function names remaining stable.

## `sources/bcc/libbpf-tools/fsdist.h`
- Purpose/role: shared filesystem-op enum and histogram layout for `fsdist`.
- Key points: `enum fs_file_op` defines the BPF/userspace index order, and `struct hist` is a `MAX_SLOTS` array. Study note: userspace labels histograms using its own `file_op_names[]`, so enum ordering is the ABI.

## `sources/bcc/libbpf-tools/fsslower.bpf.c`
- Purpose/role: generic filesystem slow-operation tracer that reports individual operations exceeding a latency threshold.
- Key points: `starts` stores per-TID `{ts,start,end,fp}` state, `events` emits `struct event`, and both kprobe and fentry/fexit dummy sections share `probe_entry`/`probe_exit`; emitted rows include op type, bytes, offset, basename, and latency. Risks/study notes: attach targets are supplied by userspace, basename only is captured, and `min_lat_ns` filtering happens after exit, so all matched entries still incur start-state tracking overhead.

## `sources/bcc/libbpf-tools/fsslower.c`
- Purpose/role: filesystem-specific userspace loader/attacher for the generic slow-op tracer, with optional CSV output and duration limit.
- Key points: `fs_configs[]` provides per-filesystem concrete function names; attach strategy mirrors `fsdist` with fentry-preferred or manual kprobes; `print_headers`/`handle_event` format human or CSV output. Risks/study notes: the semantics of `BYTES` for `F_FSYNC` come from `end - start` rather than a syscall return value, and alias-based filesystem selection can hide the need for explicit `-t`.

## `sources/bcc/libbpf-tools/fsslower.h`
- Purpose/role: event ABI for slow filesystem operation records.
- Key points: `struct event` contains latency in us, end timestamp, file offset, size, PID, operation enum, basename, and task name; `FILE_NAME_LEN` is only 32 bytes. Study note: filename truncation is likely on long basenames, and CSV/human printers both rely on this exact packed layout.

## `sources/bcc/libbpf-tools/funclatency.bpf.c`
- Purpose/role: generic function-latency histogram probe that times one attach target using either fentry/fexit or kprobe/kretprobe dummy sections.
- Key points: `starts` maps PID to start time, `hist[MAX_SLOTS]` is a BSS histogram, and rodata flags are `targ_tgid`, `units`, and `filter_cg`; `entry()` records timestamps, `exit()` computes delta, scales by `USEC/MSEC`, buckets with `log2l`, and deletes state. Risks/study notes: correct integration depends on external userspace retargeting the dummy section names to a real function and on `funclatency.h` providing compatible `MAX_PIDS/MAX_SLOTS/unit` constants.
