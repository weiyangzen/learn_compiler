## `sources/bcc/tools/offcputime.py`
Purpose: modern off-CPU profiler that aggregates blocked time by user/kernel stack, with PID/TID/thread-state filters and folded or multiline output. Important symbols: `positive_*` validators, `stack_id_err()`, eBPF maps `counts`, `start`, `stack_traces`, perf channel `warn_events`, and the `oncpu()` kprobe on `finish_task_switch*`. Dependencies/integration: Python `bcc.BPF`, `errno`, `signal`; dynamically patches `STATE_FIELD`, stack collection mode, and thresholds into the C source before loading. Risks/study notes: string-substitution-generated BPF must stay consistent with kernel field names and probe signatures; negative-duration warning path documents clock/order anomalies; lost stacks are surfaced with `ENOMEM` guidance via `--stack-storage-size`.

## `sources/bcc/tools/offwaketime.py`
Purpose: blocked-time profiler that correlates target off-CPU stacks with waker stacks, now preferring raw tracepoints and falling back to kprobes. Important symbols: PID list parsing via `positive_int()`, `build_filter()`, maps `start`, `wokeby`, `counts`, `stack_traces`, shared helpers `waker()` and `oncpu()`, plus raw tracepoint variants for `sched_switch`/`sched_wakeup`. Dependencies/integration: relies on `BPF.support_raw_tracepoint()`, `kernel_struct_has_field()` for `state/__state`, and symbolization through `b.sym`/`b.ksym`; probe strategy is selected at runtime. Risks/study notes: stores at most five PIDs/TIDs from CLI, so filtering is intentionally bounded; wake attribution is best-effort because `wokeby` entries can be overwritten or absent; stack-walk slicing (`[1:]`) intentionally hides top helper frames but can complicate exact frame accounting.

## `sources/bcc/tools/old/CMakeLists.txt`
Purpose: install wrapper for legacy tools under `share/bcc/tools/old` while stripping `.py` suffixes from installed program names. Important symbols/config: `file(GLOB PY_FILES *.py)`, `get_filename_component(... NAME_WE)`, `install(PROGRAMS ... RENAME ...)`. Dependencies/integration: plugs these archived scripts into CMake packaging without per-file declarations. Risks/study notes: `GLOB` is convenient but can miss regeneration semantics in some CMake workflows; install name loses extension, so runtime assumptions should use basename executables.

## `sources/bcc/tools/old/bashreadline.py`
Purpose: legacy uretprobe example that prints commands returned by `/bin/bash` `readline()`. Important symbols: eBPF `printret()` reads `PT_REGS_RC(ctx)` into a fixed 80-byte buffer and emits via `bpf_trace_printk`; user space attaches `attach_uretprobe(name="/bin/bash", sym="readline")`. Dependencies/integration: depends on bash using `readline` in-process and on the older `trace_fields()` text channel. Risks/study notes: architecture/register assumptions are implicit, only captures up to 79 chars plus NUL, and `bpf_trace_printk` makes this more of a sample/legacy tool than production tracing.

## `sources/bcc/tools/old/biosnoop.py`
Purpose: early block-I/O snooper that correlates request start/completion with issuing PID/comm and prints latency. Important symbols: maps `start` and `infobyreq`, probes `blk_account_io_start`, `blk_start_request`, `blk_mq_start_request`, and `blk_account_io_done`; two-stage `bpf_trace_printk` output encodes metadata then completion. Dependencies/integration: depends on `struct request` layout (`__data_len`, `__sector`, `rq_disk->disk_name`) and old block-layer probe points. Risks/study notes: multi-line trace-print protocol is fragile if lines interleave; request-layout and function names are kernel-version-sensitive; missed start entries silently drop events.

## `sources/bcc/tools/old/compactsnoop.py`
Purpose: traces memory compaction latency and optionally memory-watermark context plus kernel stack. Important symbols: compile-time toggles `EXTNEDED_FIELDS`/`NO_EXTENDED`, maps `start`, `stack_traces`, perf `events`, probes around `compact_zone`, `compaction_suitable`, and `fragmentation_index`; user helpers `zone_idx_to_str()` and `compact_result_to_str()`. Dependencies/integration: hard-codes enough MM structs to read compaction fields; runtime checks `platform.machine() == 'x86_64'`; uses perf-buffer event structs for richer output. Risks/study notes: the macro name is misspelled as `EXTNEDED_FIELDS` consistently, so it works internally but is easy to mishandle later; zone index decoding is explicitly x86_64-specific; stack capture uses `BPF_F_REUSE_STACKID`, so collisions/reuse behavior matters when studying hot paths.

## `sources/bcc/tools/old/filegone.py`
Purpose: traces file disappearance causes, distinguishing delete vs rename. Important symbols: perf event struct `data_t` with `action`, `fname`, `fname2`; version-gated `trace_unlink()` and `trace_rename()` signatures for pre/post Linux 5.12 VFS APIs; user helper `action2str()`. Dependencies/integration: hooks `vfs_unlink`, `vfs_rmdir`, and `vfs_rename`; uses `DNAME_INLINE_LEN`-sized fixed buffers from kernel `dentry->d_name`. Risks/study notes: only base names are emitted, not full paths; rename copies `fname2` using `sizeof(data.fname)` rather than `sizeof(data.fname2)` but sizes match here; filter is compile-time text substitution on PID.

## `sources/bcc/tools/old/filelife.py`
Purpose: tracks short-lived files by remembering creation time on `vfs_create` and reporting age on `vfs_unlink`. Important symbols: map `birth` keyed by `struct dentry *`, `trace_create()`, `trace_unlink()`, and text output of `delta` plus `dentry->d_iname`. Dependencies/integration: minimal BCC sample using `bpf_trace_printk` and `trace_fields()`. Risks/study notes: only files deleted after traced creation are reported; `d_iname` captures inline names only and is not a full pathname; pointer-key lifetime assumptions make this more of a heuristic tool.

## `sources/bcc/tools/old/gethostlatency.py`
Purpose: user-space DNS latency tracer for `getaddrinfo`, `gethostbyname`, and `gethostbyname2`. Important symbols: `start` hash of `val_t { host, ts }`, `do_entry()` reading `ctx->di`, `do_return()` computing microsecond latency. Dependencies/integration: attaches uprobes/uretprobes to libc (`name="c"`), assuming calling conventions where the hostname is in `di`. Risks/study notes: strongly architecture/ABI-specific, fixed 80-byte host buffer, and legacy symbol set omits newer resolver APIs; good example of user-library tracing rather than kernel events.

## `sources/bcc/tools/old/hardirqs.py`
Purpose: summarizes hard IRQ counts or execution time, either as totals or histograms. Important symbols: `irq_key_t`, maps `start`, `irqdesc`, histogram `dist`, `count_only()`, `trace_start()`, `trace_completion()`, and `STORE` code generation based on CLI mode. Dependencies/integration: hooks `handle_irq_event_percpu`, reads `irq_desc->action->name`, and uses histogram helpers from BCC. Risks/study notes: kprobe choice is explicitly acknowledged as inferior to tracepoints; timing mode keys start state by current PID, which is acceptable in hardirq context but non-obvious; count mode forbids nanoseconds/dist because semantics would conflict.

## `sources/bcc/tools/old/killsnoop.py`
Purpose: traces `kill(2)` issuance and result codes. Important symbols: per-PID temporary maps `args_pid`/`args_sig`, `kprobe__sys_kill`, `kretprobe__sys_kill`, and user-side failed-only filtering. Dependencies/integration: relies on legacy syscall symbol `sys_kill` and `ctx->ax` return extraction. Risks/study notes: syscall wrapper names vary widely on newer kernels/arches, so this is clearly archival; temporary maps are required because return probe only sees the caller PID and result.

## `sources/bcc/tools/old/memleak.py`
Purpose: outstanding-allocation/leak detector for either `malloc/free` in a process or `kmalloc/kfree` in kernel space. Important symbols: Python helpers `decode_stack()`, `run_command_get_pid()`, BPF maps `sizes`, `allocs`, manual x86_64 frame walker `get_frame()/grab_stack()`, and periodic `print_outstanding()`. Dependencies/integration: switches between uprobes on libc and kprobes on kernel allocators; code-generation substitutes stack depth, size filters, sampling, and trace verbosity. Risks/study notes: manual stack walking is x86_64-specific and subtracts two frames heuristically; allocations are keyed only by returned address, so address reuse can blur long runs; command execution mode spawns a traced child directly.

## `sources/bcc/tools/old/offcputime.py`
Purpose: first-generation off-CPU stack aggregator limited to kernel stacks and x86_64 manual unwinding. Important symbols: `key_t` with `ret[MAXDEPTH]`, `start`/`counts` maps, manual `get_frame()`, and `oncpu()` on `finish_task_switch`. Dependencies/integration: uses unrolled frame extraction instead of `BPF_STACK_TRACE`, then resolves symbols in Python. Risks/study notes: supports only PID or “user threads only” filtering, no user stacks, fixed depth 20, and architecture-specific frame walking; retained mainly as historical contrast with the modern tool.

## `sources/bcc/tools/old/offwaketime.py`
Purpose: early blocked-time aggregator combining target off-CPU kernel stacks with waker kernel stacks. Important symbols: `key_t` target/waker stack arrays, `wokeby` map, manual `get_frame()`, and paired probes on `finish_task_switch` and `try_to_wake_up`. Dependencies/integration: kernel-only/x86_64 proof-of-concept, with folded output encoding target stack, delimiter, then waker stack. Risks/study notes: fixed stack depths (`MAXWDEPTH=10`, `MAXTDEPTH=20`), no user-stack support, and wake attribution is opportunistic via `wokeby`; useful for understanding evolution toward `BPF_STACK_TRACE`-based modern tooling.

## `sources/bcc/tools/old/oomkill.py`
Purpose: legacy OOM killer tracer that emits trigger/target PIDs, comms, pages, and current `/proc/loadavg`. Important symbols: perf struct `data_t`, kprobe `oom_kill_process`, ctypes mirror `Data`, and `print_event()`. Dependencies/integration: hooks older `oom_kill_process` signature taking `task_struct *p` and reads load average in user space for context. Risks/study notes: probe signature differs from the modern tool; no stack trace capture; uses direct `bpf_probe_read` on `p->comm`, reflecting older helper style.

## `sources/bcc/tools/old/opensnoop.py`
Purpose: minimal `open(2)` tracer showing FD/error and path. Important symbols: temporary hash `args_filename`, `kprobe__sys_open`, `kretprobe__sys_open`, and user-space split of negative returns into errno. Dependencies/integration: legacy syscall-symbol tracing and `bpf_trace_printk` pipeline. Risks/study notes: only traces `sys_open`, missing `openat*`; filename pointer is stored across entry/return and dereferenced later, which works as a sample but is less robust than copying at entry.

## `sources/bcc/tools/old/profile.py`
Purpose: pre-4.9 CPU profiler using perf timer sampling plus a kprobe on `perf_misc_flags()` to aggregate stacks in-kernel. Important symbols: `key_t` with kernel/user stack IDs plus kernel RIP fixup fields, `counts`, `stack_traces`, generated `PERF_TRACE_EVENT`, and Python-side kernel-stack repair logic based on `kernel_ret_ip`. Dependencies/integration: depends on `Perf.perf_event_open`, older kernel support quirks, and manual stderr guidance for failing perf setup. Risks/study notes: heavily architecture/kernel-version-sensitive, especially the interrupt-frame skipping heuristic; modern `tools/profile.py` supersedes it.

## `sources/bcc/tools/old/softirqs.py`
Purpose: summarizes softirq execution time, optionally by CPU and as histograms. Important symbols: two alternate BPF templates (`bycpu` vs symbol-keyed), `start`, `iptr`, histogram `dist`, and manually enumerated softirq function list. Dependencies/integration: no tracepoints; instead attaches kprobes/kretprobes to known softirq handlers such as `net_rx_action` and `run_timer_softirq`. Risks/study notes: coverage depends on that hard-coded list and kernel naming; by-CPU mode uses CPU ID as hash key, otherwise IP/symbol; code contains no `--ebpf` arg despite checking `debug`.

## `sources/bcc/tools/old/stackcount.py`
Purpose: counts kernel function invocations grouped by call stack for functions matching a glob/regex pattern. Important symbols: `pattern` normalization, `key_t { ip, ret[] }`, manual `get_frame()`, `trace_count()`, and `print_frame()`. Dependencies/integration: attaches a regex kprobe set via `event_re=pattern` and aggregates in a hash map. Risks/study notes: x86_64-only manual unwinding, fixed depth 10, and PID filtering is injected as inline BPF source; a useful ancestor of richer stack tools.

## `sources/bcc/tools/old/stacksnoop.py`
Purpose: prints every kernel stack observed at one probed kernel function rather than aggregating counts. Important symbols: eBPF helper `print_frame()`, `trace_stack()`, blank-line separators, and optional verbose user formatting. Dependencies/integration: uses `bpf_trace_printk` for each frame, so output is event-by-event and higher overhead. Risks/study notes: frame walking is x86_64-specific and limited to 10 frames; suitable for debugging/proof-of-concept, not scaled tracing.

## `sources/bcc/tools/old/statsnoop.py`
Purpose: traces `stat`-family syscalls and prints result/path. Important symbols: temp map `args_filename`, `trace_entry()`, `trace_return()`, and multi-probe attachment to `sys_stat`, `sys_statfs`, `sys_newstat`. Dependencies/integration: legacy syscall names and `trace_fields()` user parsing similar to `old/opensnoop.py`. Risks/study notes: grouping `statfs` with pathname-based stat output is a historical simplification; syscall coverage is incomplete on modern kernels and libc wrappers.

## `sources/bcc/tools/old/syncsnoop.py`
Purpose: smallest possible example tracing `sync()` syscall entry. Important symbols: inline `kprobe__sys_sync` calling `bpf_trace_printk("sync()")`. Dependencies/integration: pure sample script using default trace pipe formatting. Risks/study notes: syscall symbol is legacy; no filtering or error handling; value is mostly pedagogical.

## `sources/bcc/tools/old/tcpaccept.py`
Purpose: traces successful TCP accepts and prints local/remote addresses. Important symbols: `kretprobe__inet_csk_accept`, manual extraction of `sk_protocol` bitfield, family-specific address reads, and `inet_ntoa()` formatting. Dependencies/integration: hooks transport-layer accept path rather than syscalls, so it observes accepted sockets regardless of userspace wrapper. Risks/study notes: IPv6 support is intentionally partial (“last four bytes” only); the bitfield workaround is layout-sensitive; no PID filter is actually injected despite placeholder substitution logic.

## `sources/bcc/tools/old/tcpconnect.py`
Purpose: traces successful TCP connect attempts and prints endpoint tuples. Important symbols: `currsock` temp map, `trace_connect_entry()`, `trace_connect_return()`, v4/v6 return wrappers, and address formatting helper. Dependencies/integration: hooks `tcp_v4_connect`/`tcp_v6_connect` entry and return to marry socket pointer with final return status. Risks/study notes: only reports connects whose kernel call returned success; IPv6 output is truncated to last 32 bits; socket state is keyed by current PID/TID, so nested concurrent connects per thread would race.

## `sources/bcc/tools/old/tcptop.py`
Purpose: periodically summarizes per-connection TCP send/receive throughput, with PID/container/family filters. Important symbols: IPv4/IPv6 key structs, maps `*_send_bytes`, `*_recv_bytes`, `sock_store`, helpers `tcp_send_entry/ret` and `kprobe__tcp_cleanup_rbuf`, plus batch-delete support detection. Dependencies/integration: uses `filter_by_containers(args)` and runtime kernel capability checks for `items_lookup_and_delete_batch()` and `tcp_sendpage`. Risks/study notes: one code path unconditionally clears `FILTER_FAMILY` after optional substitution, which effectively disables the IPv4/IPv6 filter and looks like a bug; transport-level tracing can be expensive under high event rates, and address display depends on socket fields at probe time.

## `sources/bcc/tools/old/wakeuptime.py`
Purpose: aggregates sleep-to-wakeup delay by waker kernel stack and target comm. Important symbols: `start`/`counts` maps, `offcpu()` on `schedule`, `waker()` on `try_to_wake_up`, manual `get_frame()`, and folded output `waker-stack;target`. Dependencies/integration: supports x86_64 and arm64 via compile-time address-range checks, unlike some other old stack walkers. Risks/study notes: start timestamps are recorded for every scheduled-out task before filtering, then filtering is applied on wake; this is simple but less selective; still fixed-depth and kernel-stack-only.

## `sources/bcc/tools/oomkill.py`
Purpose: modern OOM killer tracer that also captures a user stack trace for the killed task context. Important symbols: `data_t` adds `stack_id`, `BPF_STACK_TRACE(stack_traces, 1024)`, `kprobe__oom_kill_process(struct oom_control *oc, const char *message)`, and Python `print_event()` walking `stack_traces`. Dependencies/integration: relies on newer `oom_kill_process` signature and `oc->chosen`/`oc->totalpages`; symbolization uses `b.sym(addr, event.tpid)`. Risks/study notes: comment says “user stack trace,” but because capture occurs in a kernel kprobe context on the triggering task, stack availability and interpretation can be limited; still integrates cleanly with the older loadavg context line.

## `sources/bcc/tools/opensnoop.py`
Purpose: full modern open-tracing tool supporting PID/TID/UID/name/container/flag filters, optional full relative-path reconstruction, ring buffer output, and `--exec`. Important symbols/config: `ArgString`, `filter_by_containers`, `run_cmd/cmd_ready/cmd_exited`, ringbuf `events`, dual implementations for kfunc vs kprobe, syscall variants `open/openat/openat2`, optional `FULLPATH`, and buffer sizing via `-b`. Dependencies/integration: runtime detects syscall prefixes, `openat2` presence, and kfunc availability; integrates with BCC ring buffer and exec helper to trace spawned commands. Risks/study notes: code generation is extensive, so filter placeholders must stay synchronized across kprobe/kfunc variants; full-path reconstruction walks `task->fs->pwd` and mount ancestry and is inherently kernel-layout-sensitive; `--exec` and `-p` are mutually exclusive by design.

## `sources/bcc/tools/perlcalls.sh`
Purpose: thin language-specific wrapper invoking `lib/ucalls.py -l perl`. Integration: depends entirely on sibling `lib/ucalls.py` and passes through CLI arguments. Risk/study note: path resolution is relative to script location, so installation layout must preserve `tools/lib`.

## `sources/bcc/tools/perlflow.sh`
Purpose: wrapper for Perl function-flow tracing via `lib/uflow.py -l perl`. Integration: shell indirection keeps one generic tracer backend with language-specific presets. Risk/study note: no validation or quoting beyond `"$@"`; behavior is delegated.

## `sources/bcc/tools/perlstat.sh`
Purpose: wrapper for Perl runtime stats via `lib/ustat.py -l perl`. Integration role is packaging convenience. Risk/study note: correctness depends on external Python tool and expected language selector contract.

## `sources/bcc/tools/phpcalls.sh`
Purpose: wrapper for PHP call tracing via `ucalls.py`. Integration: same pattern as Perl wrappers, just `-l php`. Risk/study note: no standalone logic.

## `sources/bcc/tools/phpflow.sh`
Purpose: wrapper for PHP flow tracing via `uflow.py`. Integration: ensures consistent CLI surface for language-specific entry points. Risk/study note: inherits all runtime assumptions from `uflow.py`.

## `sources/bcc/tools/phpstat.sh`
Purpose: wrapper for PHP stats via `ustat.py`. Integration: packaging/UX alias only. Risk/study note: shell wrapper is intentionally minimal.

## `sources/bcc/tools/pidpersec.py`
Purpose: counts process creations per second using `sched_fork`. Important symbols: enum index `S_COUNT`, `BPF_ARRAY(stats, u64, S_MAXSTAT)`, helper `stats_increment()`, probe `do_count()`, and user-side clear-after-print loop. Dependencies/integration: one of the simplest BCC counter examples; uses array map instead of hash for fixed stat slots. Risks/study notes: counter is system-wide only, keyed nowhere else; `sched_fork` semantics are kernel-internal rather than syscall-visible.

## `sources/bcc/tools/ppchcalls.py`
Purpose: PowerPC hypercall tracer summarizing counts or latency, optionally by process, failures, errno, or a specific hcall. Important symbols: large `hcall_table`, `handle_errno()`, generated raw-tracepoint BPF on `hcall_entry`/`hcall_exit`, and two print paths `print_ppc_count_stats()` / `ppc_print_latency_stats()`. Dependencies/integration: PowerPC-specific raw tracepoints and hypercall opcode taxonomy; CLI can emit the generated BPF with filters compiled in. Risks/study notes: filtering precedence is subtle (`pid` vs `tid`, failures vs errno); latency mode needs matching entry/exit and uses `start` keyed by full `pid_tgid`; the huge opcode table is core ABI knowledge for this tool.

## `sources/bcc/tools/profile.py`
Purpose: modern CPU profiler using `BPF_PROG_TYPE_PERF_EVENT`, optional PID namespace translation, container filters, configurable hash/stack storage, and hardware `cpu-cycles` preferred over software `cpu-clock`. Important symbols/config: validators `positive_int_list`/`stack_id_err`, maps `counts` and `stack_traces`, perf handler `do_perf_event`, CLI options `--hash-storage-size`, `--stack-storage-size`, `-C`, `-A`, and idle exclusion via `pid == 0`. Dependencies/integration: uses `filter_by_containers`, `PerfType/PerfHWConfig/PerfSWConfig`, runtime probing of `bpf_get_ns_current_pid_tgid` support, and stderr redirection to suppress perf attach fallback noise. Risks/study notes: kernel IP collection is architecture-aware but still conditional on page-offset heuristics; hash-table-full and stack-collision warnings are surfaced explicitly; thread filters accept comma-separated lists, unlike the old profiler.

## `sources/bcc/tools/pythoncalls.sh`
Purpose: wrapper for Python call tracing via `ucalls.py -l python`. Integration: language alias only. Risk/study note: depends on sibling lib tool availability.

## `sources/bcc/tools/pythonflow.sh`
Purpose: wrapper for Python flow tracing via `uflow.py -l python`. Integration role is CLI convenience. Risk/study note: no independent tracing logic.

## `sources/bcc/tools/pythongc.sh`
Purpose: wrapper for Python GC tracing via `ugc.py -l python`. Integration: exposes generic runtime-GC tracer under a Python-specific name. Risk/study note: shell launcher assumes stable relative `lib` directory.

## `sources/bcc/tools/pythonstat.sh`
Purpose: wrapper for Python stats via `ustat.py -l python`. Integration: same alias pattern as other language wrappers. Risk/study note: behavior is wholly delegated.

## `sources/bcc/tools/rdmaucma.py`
Purpose: traces RDMA userspace connection-manager events and prints local/remote IPv4 or IPv6 endpoints with event type. Important symbols: perf outputs `ipv4_events`/`ipv6_events`, probe `trace_ucma_event_handler`, event-name lookup list `rdma_cm_event`, and family-specific printers using `inet_ntop`. Dependencies/integration: hooks kernel function `ucma_event_handler`, reads `rdma_cm_id->route.addr.{src,dst}_addr`, and depends on RDMA headers. Risks/study notes: returns `-EPROTONOSUPPORT` for unknown families but user space ignores that; IPv6 handling reads packed address data correctly, but printed timestamps are encoded bytes in formatting calls, reflecting Python 2 compatibility baggage.

## `sources/bcc/tools/readahead.py`
Purpose: measures read-ahead efficiency by tracking cache pages allocated during readahead and later consumed via `mark_page_accessed`/`folio_mark_accessed`, reporting unused-page count plus age histogram. Important symbols: maps `flag`, `birth`, `pages`, `dist`; dual BPF templates for kfunc vs kprobe; runtime detection of readahead, cache-allocation, and page/folio access functions. Dependencies/integration: adapts across page/folio kernel evolutions (`__page_cache_alloc`, `filemap_alloc_folio`, `_noprof`, `folio_mark_accessed`); histogram uses age in ms via `bpf_log2l`. Risks/study notes: “in readahead” is tracked per current PID, so nested or unexpected control flow could skew attribution; kernel symbol churn is handled aggressively, but failure to find any supported function exits early by design.

## `sources/bcc/tools/reset-trace.sh`
Purpose: administrative recovery script that resets debugfs tracing state after a crashed BCC session, with optional `-F` force for non-BCC tracing files too. Important symbols/config: `tracing=/sys/kernel/debug/tracing`, helpers `writefile()` and `checkfile()`, and target files like `kprobe_events`, `uprobe_events`, `current_tracer`, `events/enable`, `tracing_on`. Dependencies/integration: operates directly on tracing control files, not BCC APIs. Risks/study notes: intentionally conservative unless `-F` is used; `writefile()`/`checkfile()` compare non-comment contents, so multi-line/format drift matters; forcing can disrupt unrelated ftrace sessions.

## `sources/bcc/tools/rubycalls.sh`
Purpose: wrapper for Ruby call tracing via `ucalls.py -l ruby`. Integration: language alias over shared tooling. Risk/study note: zero standalone logic.

## `sources/bcc/tools/rubyflow.sh`
Purpose: wrapper for Ruby flow tracing via `uflow.py -l ruby`. Integration role is consistent command naming. Risk/study note: delegated behavior only.

## `sources/bcc/tools/rubygc.sh`
Purpose: wrapper for Ruby GC tracing via `ugc.py -l ruby`. Integration: shared backend with Ruby selector. Risk/study note: depends on external script semantics.

## `sources/bcc/tools/rubyobjnew.sh`
Purpose: wrapper for Ruby object-allocation tracing via `uobjnew.py -l ruby`. Integration: exposes Ruby-specific frontend for generic user-language object creation tracer. Risk/study note: shell-only entry point.

## `sources/bcc/tools/rubystat.sh`
Purpose: wrapper for Ruby stats via `ustat.py -l ruby`. Integration: packaging/CLI convenience. Risk/study note: inherits all behavior from shared Python backend.

## `sources/bcc/tools/runqlat.py`
Purpose: histograms scheduler run-queue latency, with optional per-PID/TID/PID-namespace breakdown and raw-tracepoint preference. Important symbols: `start` hash, dynamic histogram `STORAGE`, helper `trace_enqueue()`, raw tp or kprobe sched hooks, `pid_namespace()` helper handling old/new task PID storage layouts, and unit conversion via `FACTOR`. Dependencies/integration: uses `support_raw_tracepoint()`, `kernel_struct_has_field()` for task state, and runtime constants from `/proc/sys/kernel/pid_max` and `/proc/sys/user/max_pid_namespaces`. Risks/study notes: two latency sources are intentionally merged: wakeup-to-run and involuntary context-switch runnable delay; PID namespace extraction is brittle but carefully version-guarded; `pid` CLI actually filters TGID from kernel perspective.

## `sources/bcc/tools/runqlen.py`
Purpose: samples scheduler run-queue length via perf events, producing either linear histograms or occupancy summaries, optionally per CPU. Important symbols: `check_runnable_weight_field()`, partial `cfs_rq_partial` struct declaration, histogram `dist`, and direct traversal `task->se.cfs_rq->nr_running`. Dependencies/integration: uses perf-event sampling (`CPU_CLOCK`), runtime BPF compile probe to decide whether `runnable_weight` padding must exist, and `utils.get_online_cpus()` for `MAX_CPUS`. Risks/study notes: this is explicitly tied to internal scheduler struct layout and needs ongoing kernel maintenance; it subtracts the current running task so slot 0 means idle; occupancy mode interprets nonzero queue length as “queued.”

## `sources/bcc/tools/runqslower.py`
Purpose: event tracer for long scheduler delays above a threshold, with optional previous-task context. Important symbols: array map `start` sized by `MAX_PID`, perf struct `data_t`, `trace_enqueue()`, raw tp / kprobe sched hooks, and compile-time filters `FILTER_US`, `FILTER_PID`, `FILTER_TGID`. Dependencies/integration: relies on `/proc/sys/kernel/pid_max` to size the array and `kernel_struct_has_field()` for task state selection; output comes through a perf buffer. Risks/study notes: array map cannot delete, so consumed timestamps are zeroed in place; this trades memory for speed but assumes PID upper bound is manageable; like `runqlat`, it combines wakeup latency and runnable-after-preemption latency.
