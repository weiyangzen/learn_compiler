## `sources/bcc/tools/funccount.py`
- Purpose: generic counter for kernel functions, user-space functions, tracepoints, and USDT probes; dynamically generates one BPF handler per matched probe and aggregates counts in `BPF_ARRAY(counts)`.
- Important symbols/config: `Probe` parses `p/t/u` patterns, resolves libraries with `BPF.find_library/find_exe`, enforces `BPF.get_probe_limit()`, and rewrites wildcard patterns to anchored regex unless `-r` is used; `Tool` handles interval/duration/timestamp/debug/CPU/PID filtering.
- Dependencies/integration: heavy use of BCC probe discovery APIs (`get_kprobe_functions`, `get_user_functions_and_addresses`, `get_tracepoints`, `USDT.enumerate_probes`); attach path differs by probe type, and USDT attachment is preconfigured during `load()`.
- Risks/study notes: uprobe dedup is address-based and function-name-based to avoid duplicate addresses, so some aliases are intentionally dropped; CPU/PID filters are baked into generated C; empty match set is fatal; counts are cleared between intervals except on exit.

## `sources/bcc/tools/funcinterval.py`
- Purpose: measures interval between successive hits of the same function/tracepoint and prints a log2 histogram, using a single `start` timestamp slot and `BPF_HISTOGRAM(dist)`.
- Important symbols/config: pattern parsing is simpler than `funccount` and distinguishes only kernel function, `elf:symbol` uprobe, or `tracepoint`; time unit scaling is inserted through `FACTOR`, with `-u/-m` controlling output label.
- Dependencies/integration: attaches one entry probe only (`kprobe`, `uprobe` with `sym_re`, or `tracepoint`), then computes `delta = now - previous_timestamp` on each hit and updates the histogram.
- Risks/study notes: `BPF_HASH(start, u32, u64, 1)` uses a single global index `0`, so intervals are global across all matching contexts, not per-thread or per-function; this makes multi-threaded or multi-symbol matches harder to interpret.

## `sources/bcc/tools/funclatency.py`
- Purpose: measures function execution latency from entry to return and prints histograms, optionally split per matched function and with limited support for nested/recursive calls.
- Important symbols/config: `need_key = args.function or (library and not args.pid)` decides whether histogram keys include `(ip,pid)`; `-l/--level` switches from single timestamp storage to a per-thread LIFO stack (`func_stack_t`) for nested recursion handling; `avg` array stores total latency and count.
- Dependencies/integration: attaches entry/return kprobes or uprobes by regex; uses `BPF.sym` for section labels; wildcard-to-regex rewrite is enabled unless `-r` is passed.
- Risks/study notes: without `--level > 1`, only innermost invocations are correlated correctly; keyed mode for user-space without `--pid` uses `tgid` in keys to disambiguate processes; generated C is complex and verifier-sensitive because multiple templates are conditionally spliced.

## `sources/bcc/tools/funcslower.py`
- Purpose: emits individual slow-call events for selected kernel or user functions, with optional argument capture and user/kernel stack traces.
- Important symbols/config: `entry_t` stores start time, probe id, optional args, and optional stack IDs; `data_t` is the perf event payload; threshold is compiled into `DURATION_NS`; one synthetic `trace_N` entry function is generated per requested symbol.
- Dependencies/integration: attaches paired kprobe/kretprobe or uprobe/uretprobe for each function; uses `BPF_STACK_TRACE(stacks, 2048)` plus `b.sym`/`b.ksym` to symbolize stacks; supports folded output for flamegraph tooling.
- Risks/study notes: correlation key is `tgid_pid`, so nested calls in the same thread overwrite each other and only innermost calls are reliable; uprobe attachment splits on the first `:` only, so paths or symbols containing `:` are unsupported.

## `sources/bcc/tools/gethostlatency.py`
- Purpose: times libc DNS-related calls (`getaddrinfo`, `gethostbyname`, `gethostbyname2`) and prints host lookup latency events.
- Important symbols/config: `val_t` caches `comm`, host string, PID, and start timestamp per TID; `data_t` sends PID, elapsed time, command, and host over perf output.
- Dependencies/integration: attaches entry/return uprobes to libc via `name="c"` for the three symbols; optional `-p` scopes attachment to a single PID.
- Risks/study notes: correlation is per-thread only, which is correct for these synchronous calls; string capture assumes first argument is a readable user pointer and truncates hostnames at 80 bytes.

## `sources/bcc/tools/hardirqs.py`
- Purpose: summarizes hard IRQ handler counts or execution time, either as totals or log2 histograms, using IRQ tracepoints instead of legacy kprobes.
- Important symbols/config: `entry_key_t` includes both `tid` and `cpu_id` to handle idle-thread IRQs correctly; `irqnames` tracks handler names between entry/exit; `-C/-d/-N/-c` switch count mode, histogram mode, nanoseconds, and CPU filtering.
- Dependencies/integration: depends on `irq:irq_handler_entry` and `irq:irq_handler_exit` tracepoints and filters out `IRQ_NONE` returns; output uses either `dist.print_log2_hist()` or manual sorted totals.
- Risks/study notes: timing mode relies on matching entry/exit via `(current pid_tgid, cpu)` rather than IRQ number alone; in highly irregular handler flows, missed starts or lost names simply drop samples.

## `sources/bcc/tools/inject.py`
- Purpose: generates an eBPF program that conditionally overrides kernel return values to inject failures when a specified call chain and predicate sequence is observed.
- Important symbols/config: `Tool.error_injection_mapping` maps modes (`kmalloc`, `bio`, `alloc_page`) to kernel “should_fail_*” hooks; `Probe` generates entry/exit/bottom probe code, tracks chain position with `pid_struct { curr_call, conds_met, stack[] }`, and expands a custom `STRCMP(...)` predicate helper.
- Dependencies/integration: BPF-side override uses `bpf_override_return`, so the target kernel must support `CONFIG_BPF_KPROBE_OVERRIDE`; only kprobes/kretprobes are used.
- Risks/study notes: parser/validator is intentionally minimal and accepts only simple identifier syntax plus balanced predicates; many correctness guarantees are encoded in generated stack bookkeeping, so recursive or malformed specs are the main study area.

## `sources/bcc/tools/javacalls.sh`
- Purpose: thin wrapper that forwards to `tools/lib/ucalls.py -l java`.
- Important symbols/config: computes `lib=$(dirname $0)/lib` and execs the Python helper with the caller’s arguments.
- Dependencies/integration: packaging and UX shim for Java-specific entrypoint.
- Risks/study notes: no logic beyond path resolution; behavior is fully defined by `ucalls.py`.

## `sources/bcc/tools/javaflow.sh`
- Purpose: wrapper for `tools/lib/uflow.py -l java`.
- Important symbols/config: same `lib` path pattern as other shell shims.
- Dependencies/integration: exposes Java-only method flow tracing without requiring the user to pass `-l java`.
- Risks/study notes: all semantics live in `uflow.py`.

## `sources/bcc/tools/javagc.sh`
- Purpose: wrapper for `tools/lib/ugc.py -l java`.
- Important symbols/config: forwards all CLI args.
- Dependencies/integration: Java-specific GC tracing entrypoint.
- Risks/study notes: no local validation or quoting safeguards beyond shell default expansion.

## `sources/bcc/tools/javaobjnew.sh`
- Purpose: wrapper for `tools/lib/uobjnew.py -l java`.
- Important symbols/config: standard `lib` indirection.
- Dependencies/integration: exposes Java allocation summarization.
- Risks/study notes: purely a convenience frontend.

## `sources/bcc/tools/javastat.sh`
- Purpose: wrapper for `tools/lib/ustat.py -l java`.
- Important symbols/config: same wrapper pattern.
- Dependencies/integration: Java-only activity stats frontend.
- Risks/study notes: behavior inherits `ustat.py`’s attach/detach-per-interval model.

## `sources/bcc/tools/javathreads.sh`
- Purpose: wrapper for `tools/lib/uthreads.py -l java`.
- Important symbols/config: standard library path handling.
- Dependencies/integration: Java thread-event frontend.
- Risks/study notes: no standalone logic.

## `sources/bcc/tools/killsnoop.py`
- Purpose: traces `kill()` syscalls, correlating entry arguments with return value and optionally filtering by sender PID, target PID, signal list, or failures only.
- Important symbols/config: `val_t` caches sender PID, target PID, signal, and comm in `infotmp`; `data_t` is emitted on return; filters are text-substituted into the BPF C.
- Dependencies/integration: resolves the actual kernel syscall symbol via `b.get_syscall_fnname("kill")`; uses `printb` for mixed bytes formatting and `/proc/sys/kernel/pid_max` to size columns.
- Risks/study notes: signal filter is expanded as chained `sig != X && sig != Y`; if the syscall entry is missed the return silently drops; only `kill()` is instrumented, not `tgkill`/`tkill`.

## `sources/bcc/tools/klockstat.py`
- Purpose: lock contention/hold-time profiler for `mutex_lock`/`mutex_unlock`, grouped by kernel stack and split into acquisition and hold statistics.
- Important symbols/config: multiple BPF maps hold per-thread depth, acquisition timestamps, hold timestamps, stack IDs, and aggregated count/max/total reports; `enabled` gate lets the userspace loop sample only during requested intervals.
- Dependencies/integration: prefers `KFUNC_PROBE`/`KRETFUNC_PROBE` when supported, otherwise falls back to kprobes; uses `BPF_STACK_TRACE` with configurable `--stack-storage-size`; postprocessing can use hash-table batch ops.
- Risks/study notes: filtering by `caller` appears suspect because `caller.find(...)` treats match-at-offset-0 as false; nested lock tracking is depth-based rather than lock-address-based, so it profiles call sites rather than individual lock instances.

## `sources/bcc/tools/kvmexit.py`
- Purpose: counts KVM VM-exit reasons per VM/thread and prints aggregated exit-reason statistics, with vendor-specific decoding for Intel VMX and AMD SVM.
- Important symbols/config: BPF side uses a per-CPU hash `pcpu_kvm_stat` plus per-CPU cache `pcpu_cache` keyed by `pid_tgid`; userspace selects exit-reason tables from `KVM_EXIT_REASONS_BY_VENDOR` after checking `/proc/cpuinfo` and `/dev/kvm`.
- Dependencies/integration: relies on `kvm:kvm_exit` tracepoint; userspace postprocessing parallelizes per-CPU summation with `multiprocessing.Pool`; CLI supports PID/TID/vCPU/all-thread selection.
- Risks/study notes: event counts live partly in per-CPU cache and partly in the map, so postprocessing must consult both; filtering and display logic are more complex than the BPF side, especially for PID-collapse vs per-TID views.

## `sources/bcc/tools/lib/CMakeLists.txt`
- Purpose: install rules for helper scripts and text docs under `share/bcc/tools/lib` and `share/bcc/tools/doc/lib`.
- Important symbols/config: `file(GLOB PY_FILES *.py)` and `install(PROGRAMS ... RENAME ${FIL_WE})` drop the `.py` extension on installed helper executables.
- Dependencies/integration: shell wrappers in `tools/` expect these helpers under a `lib/` directory.
- Risks/study notes: glob-based installs are convenient but can unintentionally pick up new files; `.txt` docs exclude `CMakeLists.txt` explicitly.

## `sources/bcc/tools/lib/ucalls.py`
- Purpose: summarizes high-level language method calls and optionally syscalls, with either counts or total latency per method/syscall.
- Important symbols/config: language-specific USDT wiring sets `entry_probe`, `return_probe`, and argument-reading snippets; BPF maps switch between count mode (`counts`, `syscounts`) and latency mode (`times`, `entry`, `systimes`, `sysentry`) via `#define` templating.
- Dependencies/integration: supports Java/Perl/PHP/Python/Ruby/Tcl USDT plus raw syscall tracepoints; shell wrappers like `javacalls.sh` front this file.
- Risks/study notes: latency correlation for language calls assumes entry and return probes expose identical method/class arguments; recursive calls are explicitly not handled except by exact `(pid, method)` map key semantics, so same-method recursion can overwrite timestamps.

## `sources/bcc/tools/lib/uflow.py`
- Purpose: live execution-flow tracer for high-level language methods, printing nested entry/return events with indentation.
- Important symbols/config: `call_t.depth` packs both nesting depth and direction bit; `entry` map tracks current depth per `pid_tgid`; optional prefix filters are compiled into small `prefix_*` helpers for class/method matching.
- Dependencies/integration: language-specific USDT probe sets are enabled through `enable_probe`; perf output is decoded into a stream of formatted call lines.
- Risks/study notes: depth tracking is per thread, not per distinct call stack frame; return probes decrement depth even if entry was missed, but guard against underflow; Tcl has no class/file info.

## `sources/bcc/tools/lib/ugc.py`
- Purpose: traces GC begin/end probe pairs in several runtimes and emits individual GC duration events with language-specific descriptions.
- Important symbols/config: `Probe` encapsulates begin/end probe names, code fragments to save extra fields, and a Python-side formatter; `gc_event_t` carries generic numeric/string fields reused by different runtimes.
- Dependencies/integration: supports Java, Node, Python, Ruby via USDT; shell wrappers like `javagc.sh`/`nodegc.sh` front this module.
- Risks/study notes: some formatter functions appear to build strings without returning them, which would make descriptions `None`; `probe_index` is never obviously initialized in generated BPF, yet userspace indexes `probes[event.probe_index]`, so this file merits careful runtime verification.

## `sources/bcc/tools/lib/uobjnew.py`
- Purpose: summarizes object allocations in C/Java/Ruby/Tcl, grouped by size or type/class.
- Important symbols/config: `key_t` is either `size` for C or `name[50]` for managed runtimes; `val_t` accumulates `total_size` and `num_allocs`; language-specific code paths read USDT args or `malloc` size.
- Dependencies/integration: uses USDT for Java/Ruby/Tcl and a libc `malloc` uprobe for C; shell wrappers like `javaobjnew.sh` front this file.
- Risks/study notes: Ruby object allocations only know size for a few probe types (`string/hash/array`) and generic object creation counts objects without bytes; printed `key.name` is a raw char array and may need decode handling in practice.

## `sources/bcc/tools/lib/ustat.py`
- Purpose: periodically scans processes of selected high-level runtimes, attaches USDT probes, and reports per-process rates for methods, GC, object creation, class loads, exceptions, and threads.
- Important symbols/config: `Category` normalizes event families; each `Probe` discovers target PIDs by `/proc/*/comm`, enables configured USDT probes, generates one BPF counter map per event, and returns per-PID counts.
- Dependencies/integration: unlike one-shot per-process tools, this attaches globally to deduplicated uprobes with `pid=-1` after harvesting active probes from all USDT contexts; shell wrappers like `javastat.sh` and `nodestat.sh` front it.
- Risks/study notes: attach/detach occurs every interval, which is heavier but allows process discovery refresh; comments explain why raw `USDT` attach is avoided for duplicate uprobes; “newly-created processes only next interval” is an intentional design limit.

## `sources/bcc/tools/lib/uthreads.py`
- Purpose: emits thread creation/destruction events for pthreads and optionally Java runtime threads.
- Important symbols/config: `thread_event_t` carries runtime/native IDs, event type, and optional thread name; `trace_pthread` uses `pthread_start` USDT, while Java adds `thread__start` and `thread__stop`.
- Dependencies/integration: uses USDT only; shell wrapper `javathreads.sh` hardwires Java mode.
- Risks/study notes: `print_event` compares `event.type` to `"pthread"` directly even though it is a ctypes char array, so Python 3 bytes/string handling deserves scrutiny; non-Java mode still requires the target to expose `pthread_start` USDT.

## `sources/bcc/tools/llcstat.py`
- Purpose: samples hardware cache reference and miss perf events and summarizes them by PID or PID/TID plus CPU.
- Important symbols/config: BPF `key_t` includes `cpu`, `pid`, `tid`, and `comm`; `GET_TID` compile-time toggle decides whether `tid` is the real TID or duplicated PID; userspace computes hit rate from `ref_count` and `miss_count`.
- Dependencies/integration: attaches two perf-event programs with `PerfType.HARDWARE` and `PerfHWConfig.CACHE_MISSES/CACHE_REFERENCES`.
- Risks/study notes: results are sample-period scaled counts rather than exact hardware totals; hit rate clamps negative values caused by sampling skew; tool warns that VMs may not expose these perf events.

## `sources/bcc/tools/mdflush.py`
- Purpose: traces MD RAID flush requests and prints PID/command/device for each event.
- Important symbols/config: a single kprobe `kprobe__md_flush_request` reads the current comm and resolves disk name from `struct bio`; compile-time field selection handles `bio->bi_bdev` vs `bio->bi_disk`.
- Dependencies/integration: uses `BPF.kernel_struct_has_field('bio', 'bi_bdev')` to patch the correct member access before compilation.
- Risks/study notes: comments note kernel-structure churn; this is event-only tracing with no latency or size accounting.

## `sources/bcc/tools/memleak.py`
- Purpose: leak detector for outstanding user-space or kernel allocations, supporting individual allocation tracing, outstanding-allocation reports, or combined stack summaries.
- Important symbols/config: core maps are `allocs` (address -> `alloc_info_t`), `combined_allocs` (stack -> aggregate), `sizes` for in-flight allocation sizes, `memptrs` for `posix_memalign`, and `stack_traces`; macros configure size filters, sampling, stack flags, and optional “missing free” workaround.
- Dependencies/integration: user mode attaches uprobes/uretprobes to libc allocator symbols in a chosen object (`-O`), while kernel mode uses `kmem`/`percpu` tracepoints rather than kprobes for better PFN/page coverage; `--symbols-prefix` supports alternate allocator symbol prefixes.
- Risks/study notes: combined stats are maintained in-kernel for cheap reporting but can diverge if frees are missed; sampling uses `ktime % N`, which is approximate rather than true random sampling; symbolization path differs between kernel and user mode.

## `sources/bcc/tools/mountsnoop.py`
- Purpose: traces `mount`, `umount`, and newer mount API syscalls (`fsopen`, `fsconfig`, `fsmount`, `move_mount`) and reconstructs user-readable syscall strings with namespace/process context.
- Important symbols/config: BPF emits multiple event records per syscall (`EVENT_*`) to carry entry metadata, strings, parameter structs, and return value; userspace `print_event` assembles them into per-PID state dictionaries until the return event arrives.
- Dependencies/integration: imports `filter_by_containers()` to inject cgroup/mount-namespace selectors; uses `get_syscall_fnname()` and `ksymname()` to conditionally attach only to syscalls present on the running kernel.
- Risks/study notes: per-PID assembly can misassociate concurrent syscalls from the same thread group if multiple same-PID events overlap; event loss is handled by dropping incomplete calls; string capture is truncated by fixed buffers and may include binary mount data.

## `sources/bcc/tools/mptcpify.py`
- Purpose: forces eligible `socket()` calls to use `IPPROTO_MPTCP` instead of TCP by modifying the kernel return path of `update_socket_protocol`.
- Important symbols/config: BPF program uses `KMOD_RET(update_socket_protocol, ...)` and consults `work_mode` plus `support_apps` hash keyed by `TASK_COMM_LEN` names; mode `0` affects all apps, mode `1` only listed targets.
- Dependencies/integration: requires `BPF.support_fmod_ret()` and attaches with `attach_fmod_ret`; userspace seeds the app whitelist map from `-t`.
- Risks/study notes: filtering is by `comm`, so truncated process names and wrapper processes can matter; logic affects only AF_INET/AF_INET6 stream sockets with protocol `0` or `IPPROTO_TCP`; script blocks forever on `signal.pause()` and does no stats/reporting.

## `sources/bcc/tools/mysqld_qslower.py`
- Purpose: traces MySQL USDT query start/done probes and emits queries slower than a threshold.
- Important symbols/config: `start_tmp` caches timestamp and query pointer per TID; `data_t` includes PID, start timestamp, delta, and a fixed-size `query[128]`; threshold is inlined as a nanosecond constant.
- Dependencies/integration: requires a MySQL build with DTrace probes (`-DENABLE_DTRACE=1`); uses USDT probes `query__start` and `query__done`.
- Risks/study notes: query strings are truncated to 128 bytes and captured at completion from the original pointer; no CLI parser beyond positional argv, so invalid inputs fail via custom `usage()` only.

## `sources/bcc/tools/netqtop.c`
- Purpose: eBPF program for per-queue TX/RX packet distribution and throughput stats on a selected network interface.
- Important symbols/config: `name_map` stores the target interface name, `tx_q`/`rx_q` aggregate `queue_data`, `name_filter()` compares interface name using a `union name_buf`, and `updata_data()` buckets packet sizes into coarse ranges.
- Dependencies/integration: consumed by `netqtop.py` via `src_file`; hooks `net:net_dev_start_xmit` and `net:netif_receive_skb` tracepoints and depends on helpers like `skb_rx_queue_recorded()`.
- Risks/study notes: `updata_data()` appears to classify by integer division equality (`len / 64 == 0`, etc.), so bucket boundaries are effectively `<64`, `<512`, etc., despite label text; TX path reads `skb->queue_mapping` directly while RX path must handle missing queue annotations.

## `sources/bcc/tools/netqtop.py`
- Purpose: userspace frontend for `netqtop.c`, selecting an interface, computing queue counts from sysfs, and printing per-queue packet-size/throughput tables.
- Important symbols/config: `Devname` seeds BPF `name_map`; `print_table()` and `print_result()` format TX and RX maps, optionally adding BPS/PPS.
- Dependencies/integration: loads `netqtop.c` with `BPF(src_file=EBPF_FILE)`, checks for hash-table batch deletion support, and reads `/sys/class/net/<if>/queues` to determine queue counts.
- Risks/study notes: assumes `EBPF_FILE = "netqtop.c"` is reachable from current working directory; output totals depend on periodic map clearing, so interval choice directly affects derived throughput.

## `sources/bcc/tools/nfsdist.py`
- Purpose: histogram of latency for several NFS operations (`read`, `write`, `open`, `getattr`), optionally filtered by PID and scaled to usec/msec.
- Important symbols/config: `start` map stores entry timestamps per TID; `dist_key_t` combines operation name and histogram slot; `trace_return()` is reused by small per-operation wrappers.
- Dependencies/integration: attaches kprobe/kretprobe pairs to `nfs_file_*` and `nfs_getattr`, with optional `nfs4_file_open` support if that symbol exists.
- Risks/study notes: entry timestamp key is only TID, so overlapping NFS operations of different types within one thread can overwrite each other; operation names are fixed short strings copied into the histogram key.

## `sources/bcc/tools/nfsslower.py`
- Purpose: emits individual NFS operations whose latency exceeds a threshold, covering read/write/open/getattr plus commit operations.
- Important symbols/config: `entryinfo` caches timestamps and file/dentry context, `commitinfo` handles `nfs_commit_*` correlation, and `data_t` perf events encode type, bytes, offset, latency, PID, task, and filename.
- Dependencies/integration: mixes kprobe/kretprobe instrumentation for common file ops with either raw tracepoints or fallback kprobes for NFS commit events; uses a compile flag to silence a kernel-header warning.
- Risks/study notes: filename capture walks kernel structures manually and depends on dentry state; return size uses `PT_REGS_RC(ctx)` cast to `u32`, so negative error codes are not preserved as signed values in output.

## `sources/bcc/tools/nodegc.sh`
- Purpose: wrapper for `tools/lib/ugc.py -l node`.
- Important symbols/config: same `lib` path convention as Java wrappers.
- Dependencies/integration: Node-specific GC frontend.
- Risks/study notes: no standalone logic.

## `sources/bcc/tools/nodestat.sh`
- Purpose: wrapper for `tools/lib/ustat.py -l node`.
- Important symbols/config: forwards all args to the generic stats helper.
- Dependencies/integration: Node-specific activity stats frontend.
- Risks/study notes: semantics are entirely in `ustat.py`.

## `sources/bcc/tools/numasched.py`
- Purpose: traces task NUMA-node switches by sampling `bpf_get_numa_node_id()` on each scheduler switch and reporting changes per thread.
- Important symbols/config: `numaid_info` tracks last seen NUMA node per TID; filters for PID/TID are compiled into the tracepoint program, while `comm` filtering is done in userspace.
- Dependencies/integration: hooks `sched:sched_switch` tracepoint and emits `data_t` perf events with old/new node IDs and command name.
- Risks/study notes: it records the NUMA node seen when the current task executes the tracepoint, so interpretation is “task observed on node X at switch time,” not a migration reason; `comm` filtering in userspace means unwanted events still traverse perf output.
