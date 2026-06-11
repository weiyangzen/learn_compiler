## `sources/bcc/tools/biosnoop.py`
Purpose: block I/O tracer that emits per-request latency, sector, bytes, read/write flag, optional queue time, disk filter, and optional sequential/random pattern.
Important symbols/config: embedded BPF uses `start`, `infobyreq`, optional `last_sectors`, and `events`; keys are `(dev,rwflag,sector)` to correlate start/completion; runtime rewrites `__RQ_DISK__`, `DISK_FILTER`, and `##QUEUE##`; prefers block tracepoints and falls back to kprobes.
Dependencies/integration: depends on BCC `BPF`, `/dev/<disk>` stat info, and `/proc/diskstats` for major/minor to name mapping; integrates with kernel block layer variants via `kernel_struct_has_field`, `tracepoint_exists`, and `get_kprobe_functions`.
Risks/study notes: correlation by `(dev,rwflag,sector)` can collide across reused requests or identical sectors; pattern classification compares current sector to prior end sector and is simplistic; missing start entries are silently dropped; output name defaults to `?` when issuer capture was missed.

## `sources/bcc/tools/biotop.py`
Purpose: top-like block I/O summary by process/disk/direction over intervals, aggregating bytes, I/O count, and average latency.
Important symbols/config: BPF maps `start`, `whobyreq`, `counts`; summary key `info_t` includes `pid`, `rwflag`, major/minor, and `name`; `FILTER_PID` is text-substituted; batch delete support is detected via `bpf_map_ops.map_lookup_and_delete_batch`.
Dependencies/integration: uses block tracepoints when available, else start/done kprobes plus request-start probes; user space reads `/proc/loadavg` and `/proc/diskstats` for display.
Risks/study notes: keying by `(dev,sector)` omits write flag at summary time and can still miss/merge events if requests overlap; PID filtering occurs both at request capture and completion cleanup; average latency is derived from accumulated microseconds, so only interval-local state matters.

## `sources/bcc/tools/bitesize.py`
Purpose: histogram of block I/O sizes in KB grouped by issuing process name.
Important symbols/config: single tracepoint program on `block:block_rq_issue`; histogram key is `{name, log2(bytes/1024)}` stored in `BPF_HISTOGRAM(dist, struct proc_key_t)`.
Dependencies/integration: pure tracepoint-based BCC tool with no kprobe/kernel-version branching; user space blocks until Ctrl-C then prints histogram.
Risks/study notes: process grouping is by `args->comm`, not PID; histogram buckets use integer KB and `bpf_log2l`, so sub-KB requests collapse to lower buckets; no interval mode or filtering.

## `sources/bcc/tools/bpflist.py`
Purpose: inventory current BPF usage by scanning process FDs and optionally open kprobe/uprobe events.
Important symbols/config: `counts[(pid,type)]` aggregates anon-inode BPF FD kinds and optionally probe event counts; verbosity `-v/-vv` controls counting and raw event listing.
Dependencies/integration: user space only; reads `/proc/*/fd`, `/proc/<pid>/comm`, and `/sys/kernel/debug/tracing/{k,u}probe_events`; relies on BCC/USDT imports but only BPF is actually used for helper constants.
Risks/study notes: only recognizes bcc-created probe names matching `_bcc_<pid>`; racey against process exit/FD churn; pinned objects are mentioned in banner but not enumerated in this snippet.

## `sources/bcc/tools/btrfsdist.py`
Purpose: latency histogram for btrfs read/write/open/fsync operations, optionally PID-filtered and scaled to us/ms.
Important symbols/config: BPF `start` map keyed by TID and `dist` histogram keyed by operation name plus log2 latency bucket; `BTRFS_FILE_OPERATIONS` is resolved from `/proc/kallsyms` and injected; reads/opens use generic VFS hooks with `f_op` filtering.
Dependencies/integration: attaches kprobe/kretprobe pairs to `generic_file_read_iter`, `btrfs_file_write_iter`, `generic_file_open`, and `btrfs_sync_file`; depends on `CONFIG_KALLSYMS_ALL` for symbol resolution.
Risks/study notes: hard-codes older btrfs/VFS call paths; missing `start` entries are silently ignored; per-TID state means nested traced ops on one thread could overwrite timestamps.

## `sources/bcc/tools/btrfsslower.py`
Purpose: event tracer for slow btrfs reads/writes/opens/fsyncs above a millisecond threshold, with optional CSV and bounded duration.
Important symbols/config: `entryinfo` stores `{ts,offset,file*}` by `pid_tgid`; `trace_return` computes `delta_us`, filters via injected `FILTER_US`, copies filename from `dentry->d_name`, and submits `data_t` with op type.
Dependencies/integration: same kallsyms-based `btrfs_file_operations` filtering as `btrfsdist`; perf buffer in user space decodes op codes `R/W/O/S`.
Risks/study notes: uses `PT_REGS_RC(ctx)` as `size`, which is meaningful for read/write return values but less so for open/fsync; only basename is captured, not full path; frequent cached I/O can make overhead significant.

## `sources/bcc/tools/cachestat.py`
Purpose: interval cache hit/miss/dirty estimator from selected page-cache-related kernel hooks.
Important symbols/config: BPF `counts` keyed by enum `NF_APCL/MPA/MBD/APD`; user space derives `total`, `misses`, `hits`, and ratio from those counters and also prints `Buffers`/`Cached` from `/proc/meminfo`.
Dependencies/integration: attaches to `filemap_add_folio` or `add_to_page_cache_lru`, `folio_mark_accessed` or `mark_page_accessed`, `mark_buffer_dirty`, plus dirtied-page fallbacks to kprobe or writeback tracepoints.
Risks/study notes: metrics are heuristic, not exact cache accounting; negative intermediate values are clamped/reset; behavior depends heavily on kernel internals and fallback availability.

## `sources/bcc/tools/cachetop.py`
Purpose: curses UI showing per-process cache access/miss/dirty counts and read/write hit percentages over intervals.
Important symbols/config: BPF `counts` key includes `{nf,pid,uid,comm}`; user space groups by `"pid-uid-comm"` and computes access/miss/read-hit/write-hit fields, then sorts interactively.
Dependencies/integration: same hook set and fallbacks as `cachestat`; uses `pwd.getpwuid`, `/proc/meminfo`, and curses input for sort direction/field.
Risks/study notes: hit-percentage math is simplistic and based on sampled counters, not actual cache semantics; grouping by decoded `comm` can merge threads with same name under same pid/uid string key; curses UI truncates to terminal height.

## `sources/bcc/tools/capable.py`
Purpose: trace `cap_capable()` security capability checks, optionally audit-only, PID-filtered, container-filtered, stack-traced, and deduplicated.
Important symbols/config: event payload includes `tgid/pid/uid/cap/audit/insetid/comm` and optional stack IDs; `seen` hash suppresses duplicates under `--unique`; capability number to name mapping is maintained in Python.
Dependencies/integration: uses `filter_by_containers(args)` to inject cgroup/mount-namespace filters; optional `BPF_STACK_TRACE(stacks)` and `bpf_get_current_cgroup_id()` support dedupe by process or cgroup.
Risks/study notes: decoding of `cap_opt` depends on `CAP_OPT_NONE` availability; uniqueness can hide repeated events that differ only in runtime context; stack lookup failures are partially tolerated via `-EFAULT` check.

## `sources/bcc/tools/cobjnew.sh`
Purpose: tiny shell wrapper delegating to `lib/uobjnew.py -l c`.
Important symbols/config: computes `lib=$(dirname $0)/lib` and forwards all args unchanged.
Dependencies/integration: assumes sibling `lib/uobjnew.py` exists and is executable/interpretable; integration role is CLI convenience for generating C-oriented uprobe skeletons.
Risks/study notes: no quoting around `$(dirname $0)` or `$lib`, so paths with spaces are fragile; behavior is entirely determined by the downstream Python tool, which is not shown here.

## `sources/bcc/tools/compactsnoop.py`
Purpose: trace memory compaction begin/end with latency, zone/node/order, mode, status, optional stack traces, and optional extended watermark/fragmentation fields.
Important symbols/config: `start` map keyed by `pid_tgid`; extended mode toggles misspelled macro `EXTNEDED_FIELDS` consistently; raw tracepoint `mm_compaction_suitable` seeds zone metadata, tracepoints `mm_compaction_begin/end` add timing and completion.
Dependencies/integration: architecture-specific `zone_idx_to_str` mapping is implemented in Python for `x86_64`, `ppc64le`, `aarch64`; optional kretprobe on `fragmentation_index` enriches events.
Risks/study notes: platform support is manually gated; extended field path relies on compaction control flow ordering and may miss manual compaction paths; zone index decoding is kernel-layout-sensitive.

## `sources/bcc/tools/cpudist.py`
Purpose: histogram of on-CPU or off-CPU time, optionally per PID/TID, with optional namespace-aware PID translation and aggregate extension stats.
Important symbols/config: `start` map keyed by `{pid,cpu}`; `dist` is either global or keyed by `{id,slot}`; optional `extension` array accumulates total/count; idle exclusion defaults to `pid==0` unless `-I`.
Dependencies/integration: attaches to `finish_task_switch` kprobe regex; uses `bpf_get_ns_current_pid_tgid` when supported and stores translation in `ns_pid`; max map size uses `/proc/sys/kernel/pid_max`.
Risks/study notes: scheduler timing is inferred from switch boundaries and can drop backward-time anomalies; namespace translation path depends on kernel >= 5.7; mixed PID/TID/per-process modes change histogram section semantics.

## `sources/bcc/tools/cpuunclaimed.py`
Purpose: sample run-queue lengths via perf events to estimate system-wide “unclaimed idle CPU,” plus verbose CSV/debug modes.
Important symbols/config: BPF perf-event handler reads `task->se.cfs_rq->nr_running` using a partial `cfs_rq` layout with conditional `runnable_weight`; user space groups per-CPU samples by timestamp proximity and derives running/idle/queued counts.
Dependencies/integration: relies on `PerfType.SOFTWARE/TASK_CLOCK`, multiprocessing CPU count, and optional compile-time probe `check_runnable_weight_field()` to adapt to kernel layout shifts.
Risks/study notes: heavily assumption-driven: synchronized sample offsets, all CPUs online, stable `cfs_rq` layout; exits if sample skew exceeds threshold because conclusions become unreliable; grouping/estimation is entirely in Python, not kernel-side.

## `sources/bcc/tools/criticalstat.py`
Purpose: detect long critical sections with IRQs or preemption disabled, excluding sections overlapping CPU idle.
Important symbols/config: per-CPU arrays `sts` and `isidle` track active section state and idle overlap; tracepoint template expands to `preemptirq:preempt_*` or `preemptirq:irq_*`; events carry timing, CPU, stack ID, and four caller/parent offsets.
Dependencies/integration: requires debugfs tracing events from specific kernel configs and uses `power:cpu_idle` plus `preemptirq:*`; user space resolves offsets relative to `_stext` and prints kernel stack traces.
Risks/study notes: correctness depends on tracepoint availability/config and on the overlap-state machine being complete; uses per-CPU single-slot state, so nested/overlapping same-CPU sections are not modeled; broad exception in `print_event` exits the tool on unexpected decode issues.

## `sources/bcc/tools/dbslower.py`
Purpose: trace slow MySQL/PostgreSQL queries over a threshold using either USDT probes or MySQL uprobes/uretprobes.
Important symbols/config: `temp` stores start timestamp and query source; `data_t` emits `pid,timestamp,duration,query`; mode macros `USDT/MYSQL56/MYSQL57/THRESHOLD` are text-injected based on CLI and symbol inspection.
Dependencies/integration: PostgreSQL path is USDT-only; MySQL uprobe mode inspects exported `dispatch_command` symbols via BCC helpers; autodiscovery uses `pidof`.
Risks/study notes: uprobes are MySQL-version-specific and infer calling convention from symbol names; query text is truncated to 256 bytes; autodiscovery and USDT availability can fail silently outside expected packaging/builds.

## `sources/bcc/tools/dbstat.py`
Purpose: interval histogram of MySQL/PostgreSQL query latencies using USDT `query__start/query__done`.
Important symbols/config: simple `temp` timestamp map plus global `latency` histogram; threshold filter is injected in nanoseconds but histogram is scaled to us or ms for display.
Dependencies/integration: resolves target PIDs via `pidof` if unspecified, enables USDT probes per PID, and prints histograms periodically.
Risks/study notes: no per-process breakdown, only combined latency distribution; relies entirely on database binaries exposing expected USDT probes; threshold filtering happens before scaling, so displayed buckets reflect only post-filter events.

## `sources/bcc/tools/dcsnoop.py`
Purpose: trace dcache lookups, defaulting to misses and optionally including fast-path references.
Important symbols/config: `entrybypid` stores lookup name by TID on `d_lookup` entry; `kretprobe__d_lookup` reports misses when return is null; optional `trace_fast` hooks `lookup_fast` and emits type `LOOKUP_REFERENCE`.
Dependencies/integration: depends on VFS internal functions `d_lookup` and `lookup_fast`; user space prints elapsed wall time since startup.
Risks/study notes: tightly coupled to kernel namei internals and function signatures; filename capture is basename only; “all lookups” mode mixes fast references and slow-path misses, not a full lookup taxonomy.

## `sources/bcc/tools/dcstat.py`
Purpose: per-interval dcache reference/slow/miss counters and hit rate.
Important symbols/config: `BPF_ARRAY(stats, u64, S_MAXSTAT)` indexed by enum values; `lookup_fast` counts references, `d_lookup` return probe counts slow path and misses.
Dependencies/integration: attaches kprobe regex for `lookup_fast` and kretprobe on `d_lookup`; user space computes `/s` rates and hit%.
Risks/study notes: metric definitions are explicitly tied to then-current VFS implementation, not abstract cache semantics; hit% is `REFS-MISS` over `REFS`, so interpretation depends on component-lookup behavior.

## `sources/bcc/tools/deadlock.c`
Purpose: kernel-side state tracking for lock-order inversion detection in a traced process.
Important symbols/config: `thread_to_held_mutexes` maps TID to up to `MAX_HELD_MUTEXES` currently held locks; `edges` stores observed lock-order edges with acquisition stack IDs and comm; `thread_to_parent` stores clone parent metadata; `stack_traces` captures user stacks.
Dependencies/integration: intended for user-space uprobes on lock/unlock symbols plus a clone kretprobe; `MAX_THREADS/MAX_EDGES/MAX_TRACES` are compile-time placeholders filled by `deadlock.py`.
Risks/study notes: fixed held-lock bound means excess nesting is dropped; self-lock recursion is suppressed to reduce noise, so recursive-mutex deadlocks are not representable; uses unrolled loops and BPF map updates heavily, so verifier and memory limits are central constraints.

## `sources/bcc/tools/deadlock.py`
Purpose: user-space controller and graph analysis for `deadlock.c`, attaching probes, reconstructing the mutex graph, detecting cycles, and printing evidence.
Important symbols/config: custom `DiGraph`, SCC/cycle detection adapted from networkx, `print_cycle()` for reporting, and `symbolize_with_objdump()` fallback for user symbols; CLI allows custom lock/unlock symbols and graph dump sizing knobs.
Dependencies/integration: loads `deadlock.c`, substitutes map sizes, attaches clone kretprobe and per-symbol uprobes on the target binary or pthread library, then reads `edges`, `thread_to_parent`, and `stack_traces`.
Risks/study notes: scans the full `edges` map every second, so large graphs can be expensive; correctness depends on symbolized lock/unlock functions not being inlined and on complete attach order; only cycles observed during tracing are detectable.

## `sources/bcc/tools/dirtop.py`
Purpose: interval top-style directory I/O summary, aggregating reads/writes and bytes for matched root directories.
Important symbols/config: BPF `counts` keyed by directory inode ID; Python expands globs from `--root-directories`, substitutes inode array `DIRECTORY_INODES` and `INODES_NUMBER`, and walks up parent dentries in BPF up to 50 levels to find a tracked ancestor.
Dependencies/integration: attaches to `vfs_read`/`vfs_write`; uses `glob`, `os.lstat`, and `stat.ST_INO` to precompute tracked directory inodes; batch hash ops are used when supported.
Risks/study notes: hard limit of 15 directories is enforced to keep BPF program/verifier manageable; inode-only matching ignores mount/device context and can alias; parent walk depth is fixed and may miss deeply nested matches.

## `sources/bcc/tools/drsnoop.py`
Purpose: trace direct reclaim latency with reclaimed page count, optional PID/TID/UID/name filters, and optional captured VM free-page state.
Important symbols/config: start/end vmscan tracepoints use `start` map keyed by `pid_tgid`; beginning snapshot stores `vm_stat[]` copied from resolved `vm_stat`/`vm_zone_stat` kernel symbol; verbose display prints `NR_FREE_PAGES` converted to KB.
Dependencies/integration: requires `/proc/kallsyms` symbol lookup and `CONFIG_KALLSYMS_ALL`; uses `ArgString` for substring filtering in user space.
Risks/study notes: `vm_stat` symbol choice is kernel-version-sensitive and copied wholesale, increasing event size; filter by name happens only after receiving events; only begin/end pairs on same thread are correlated.

## `sources/bcc/tools/execsnoop.py`
Purpose: trace `execve` syscalls, reconstruct argv, and optionally show failures, timestamps, UID, CPU, parent PID/command, regex filters, and container filters.
Important symbols/config: BPF emits separate `EVENT_ARG` and `EVENT_RET` records; argv strings are accumulated in Python `defaultdict(list)` per PID until return; `MAXARG`, UID/PPID filters, and `CPU_RUNNING_ON` access path are injected dynamically.
Dependencies/integration: attaches kprobe/kretprobe to the resolved `execve` syscall; uses `filter_by_containers(args)` and BTF/kernel checks for `task_struct.cpu`; fallback `get_ppid()` reads `/proc/<pid>/status`.
Risks/study notes: argv assembly is best-effort and keyed only by PID, so very short-lived/reused PIDs can confuse state; max-args truncates with literal `...`; only `execve`, not `execveat`, is traced here.

## `sources/bcc/tools/exitsnoop.py`
Purpose: trace process or thread exits from `sched:sched_process_exit`, with optional fail-only filtering, timestamps, labels, and importable module API.
Important symbols/config: `_embedded_c()` synthesizes the BPF program with `FILTER_PID`, `FILTER_EXIT_CODE`, and `PROCESS_START_TIME_NS`; `initialize()` retries with `--timespec` for older kernels exposing `task->start_time` differently.
Dependencies/integration: tracepoint-only design, no manual attach logic beyond BPF loading; module-style `initialize()` and `snoop()` make this reusable outside script mode.
Risks/study notes: default mode suppresses thread exits by requiring `pid==tgid`; start-time compatibility detection is heuristic and error-string-based; event output infers signal/core-dump status from `exit_code` bit packing.

## `sources/bcc/tools/ext4dist.py`
Purpose: ext4 operation latency histogram for read/write/open/fsync, with us/ms scaling and PID filtering.
Important symbols/config: same `start`/`dist` pattern as `btrfsdist`; runtime chooses between direct `ext4_file_read_iter` tracing and generic-read plus `ext4_file_operations` address filter injected from `/proc/kallsyms`.
Dependencies/integration: attaches ext4-specific probes for write/open/fsync and dynamic read probe selection based on kernel symbol availability.
Risks/study notes: read-path compatibility logic is kernel-version-driven and specific to ext4’s historical implementation; histogram only captures traced function duration, not broader request lifecycle.

## `sources/bcc/tools/ext4slower.py`
Purpose: slow-event tracer for ext4 reads/writes/opens/fsyncs, printing one line per operation above a threshold.
Important symbols/config: `entryinfo` stores `file*`, offset, and timestamp; `FILTER_US` and `FILTER_PID` are injected; output event includes op type, return size, offset, latency, task, and basename.
Dependencies/integration: resolves `ext4_file_operations` from kallsyms and selects `ext4_file_read_iter` vs `generic_file_read_iter` based on symbol presence.
Risks/study notes: same basename-only output and per-thread overwrite caveats as other slower tools; open/fsync “size” uses return code field; kernel symbol dependency makes unprivileged or stripped environments fail early.

## `sources/bcc/tools/f2fsslower.py`
Purpose: slow-event tracer for f2fs file operations, structurally parallel to `ext4slower` but with optional ring buffer transport.
Important symbols/config: compile-time substitutions fill `F2FS_FILE_OPERATIONS`, `FILTER_PID`, `FILTER_US`, and either `BPF_RINGBUF_OUTPUT` or `BPF_PERF_OUTPUT`; cleanup path deletes `entryinfo` after emission/filter.
Dependencies/integration: dynamic selection of `f2fs_file_read_iter` vs `generic_file_read_iter`; ring-buffer support is detected via `kernel_struct_has_field(bpf_ringbuf, waitq)`.
Risks/study notes: transport mode changes user-space polling API; `PERF_MODE` is controlled in Python, not BPF, so deployment behavior varies with kernel features; like siblings, only basename and single-thread-local outstanding op are captured.

## `sources/bcc/tools/filegone.py`
Purpose: trace successful file deletion and rename events and report why a file “went away.”
Important symbols/config: `currdata` caches per-TID rename/unlink metadata until function return; runtime substitutes correct `vfs_rename`/`vfs_unlink` signatures for old/new kernels using BTF field checks on `renamedata`.
Dependencies/integration: kprobes on `vfs_unlink`, `vfs_rmdir`, `vfs_rename` plus corresponding kretprobes; user space maps action byte `'D'/'R'` to `DELETE/RENAME`.
Risks/study notes: failed operations are intentionally suppressed at return; only basenames are captured, not full paths; rename output is source basename to destination basename without directory context.

## `sources/bcc/tools/filelife.py`
Purpose: trace lifespan of short-lived files from creation to successful unlink, reporting deleter and age.
Important symbols/config: `birth` maps `dentry* -> create_ts`; `unlink_data` caches pending unlink event until return; creation can come from `vfs_create`, `security_inode_create`, or `vfs_open` with `FMODE_CREATED`; unlink/create signatures are patched per kernel.
Dependencies/integration: attaches to VFS create/open/unlink hooks and optional `security_inode_create`; user space prints age in seconds from `delta` ms.
Risks/study notes: keyed by `dentry*`, so dentry reuse or missed creation can skew ages; only successful unlinks emit and clear `birth`; creation timestamp may be overwritten by multiple creation-path hooks.

## `sources/bcc/tools/fileslower.py`
Purpose: trace slow synchronous VFS reads/writes across filesystems, optionally restricted to regular files and/or one TGID.
Important symbols/config: `entryinfo` keyed by TID stores size, timestamp, basename, and comm; entry probes reject async I/O by requiring `read_iter`/`write_iter`; `MIN_US`, `TGID_FILTER`, and `TYPE_FILTER` are injected.
Dependencies/integration: prefers `__vfs_read/__vfs_write` with fallback to `vfs_read/vfs_write`; no filesystem-specific filtering, so it sits above fs-specific tools in the stack.
Risks/study notes: basename capture truncates to `DNAME_INLINE_LEN`; only synchronous VFS paths are observed, so AIO and many other operations are absent; overhead can be high because probes sit on very hot generic paths.

## `sources/bcc/tools/filetop.py`
Purpose: top-style per-thread file I/O summary by file, with optional directory restriction and read-only/write-only modes.
Important symbols/config: BPF summary key `info_t` includes inode/dev/rdev/pid/name_len/comm/name/type; `DIRECTORY_FILTER` can be substituted with a parent-inode equality check from `-d`; user space sorts on selected metric and truncates long basenames.
Dependencies/integration: attaches to `vfs_read`/`vfs_write`; uses `os.lstat` to resolve directory inode and batch map ops when available.
Risks/study notes: directory filter checks only immediate parent inode, not recursive ancestry; key includes basename and inode metadata, so renamed files or inode reuse affect grouping; non-regular filtering is based on `i_mode` at event time.
