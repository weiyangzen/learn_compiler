## `sources/bcc/libbpf-tools/sigsnoop.bpf.c`
eBPF side of signal tracing: it records `kill`/`tkill`/`tgkill` entry state in `values`, emits completed events through `events`, and can alternatively emit directly from `signal_generate`. Key configuration is via rodata (`filtered_pid`, `target_signals`, `failed_only`); `get_tcomm()` uses `bpf_task_from_pid` when available and otherwise writes `"N/A"`. Main risks are the signal bitmask design (`1 << (sig - 1)` in an `int`) and direct filtering logic: user space only populates 1..31, so the advertised real-time signal support is not actually wired through here.

## `sources/bcc/libbpf-tools/sigsnoop.c`
CLI/loader for `sigsnoop`: parses PID/signal/failure/name modes, toggles between syscall-only and tracepoint-only attachment, loads the skeleton, and prints perf-buffer events. Important symbols are `sig_name[]`, `parse_arg()`, `support_bpf_task_from_pid()`, and the autoload switches on `sig_trace` vs the `kill*`/`tkill*`/`tgkill*` probes. Biggest visible risk is that `-s` rejects signals above 31 even though the tool claims standard and real-time signal coverage; `support_bpf_task_from_pid()` also probes BTF without visible cleanup, which is harmless for this short-lived tool but worth noting.

## `sources/bcc/libbpf-tools/sigsnoop.h`
Shared ABI between kernel and user sides for `sigsnoop`. `struct event` carries sender PID/COMM, target PID/COMM, signal number, and syscall/tracepoint result, so layout stability matters for perf-buffer decoding. Study note: this header is the only schema tying the BPF map value and user-space event printer together.

## `sources/bcc/libbpf-tools/slabratetop.bpf.c`
eBPF collector for slab allocation rates, attached to `kmem_cache_alloc` or `kmem_cache_alloc_noprof`. It keys `slab_entries` by the kernel `name` pointer and stores a copied cache name plus running `count` and `size`; `target_pid` is the only runtime filter. Main risk is concurrency: `valuep->count++` and `valuep->size += ...` are non-atomic updates to shared hash-map values, so heavily contended caches can lose increments.

## `sources/bcc/libbpf-tools/slabratetop.c`
User-space sampler for slab allocation totals: it selects the available kprobe symbol, sleeps by interval, dumps and sorts `slab_entries`, prints top rows, then deletes map contents for the next window. Important knobs are `sort_by`, `output_rows`, `clear_screen`, and positional `interval`/`count`; it depends on `trace_helpers.h` for timestamps/load average and on `kprobe_exists()` for symbol selection. Integration-wise this is a classic “periodic snapshot + destructive reset” tool, so study the map iteration/delete loops and their race exposure with in-flight kernel updates.

## `sources/bcc/libbpf-tools/slabratetop.h`
Shared schema for slab-rate aggregation. `struct slabrate_info` holds a copied cache `name`, allocation `count`, and accumulated `size`; `CACHE_NAME_SIZE` bounds both kernel copies and user printing. This file defines the map value ABI only; keys stay private to the BPF side.

## `sources/bcc/libbpf-tools/softirqs.bpf.c`
eBPF program for softirq timing, supporting either aggregate counters (`counts[]`, `time[]`) or per-vector histograms (`hists[]`) in BSS. It stores one per-CPU start timestamp in the `start` percpu array, filters by `targ_cpu`, and converts ns to us unless `targ_ns` is set. A study point is the dual attach strategy (`tp_btf/*` and `raw_tp/*`); a risk is that the single per-CPU `start` slot can be overwritten if the same CPU observes overlapping/nested softirq entry/exit behavior.

## `sources/bcc/libbpf-tools/softirqs.c`
User-space driver for softirq summaries. `env` controls histogram vs totals, ns vs us, optional count column, CPU filter, and interval/count behavior; it chooses BTF tracepoints when available and otherwise raw tracepoints, then reads directly from memory-mapped BSS. Integration depends on `softirqs_bpf__bss` staying layout-compatible with the BPF globals; the Linux 5.7+ mmap requirement is enforced explicitly.

## `sources/bcc/libbpf-tools/softirqs.h`
Minimal shared histogram schema. `MAX_SLOTS` sizes the log2 histogram and `struct hist` is reused by BPF BSS and user-space printers. Study note: this header deliberately contains no softirq enum; that mapping is local to `softirqs.c`.

## `sources/bcc/libbpf-tools/solisten.bpf.c`
eBPF tracer for `inet_listen`, with both kprobe/kretprobe and `fexit` implementations. `fill_event()` extracts socket family/type, port, local address, and task name; kprobe mode stages data in `values` by TID, while `fexit` emits in one shot to `events`. Risks are mostly protocol assumptions: `handle_event` on the user side treats non-`AF_INET` as IPv6, and the BPF side does not reject other families inside `fill_event()`.

## `sources/bcc/libbpf-tools/solisten.c`
CLI/loader for listen tracing. It ensures CO-RE BTF, applies PID filtering via rodata, prefers `fexit` when `fentry_can_attach("inet_listen", NULL)` succeeds, and prints perf events with optional timestamps. Important dependencies are `btf_helpers.h` for `ensure_core_btf()` and `trace_helpers.h` for timestamp formatting; study the attach-mode switch because it disables either the kprobe pair or the single `fexit` program.

## `sources/bcc/libbpf-tools/solisten.h`
Shared event layout for listen tracing. `struct event` packs address storage, PID, encoded `proto` (`family << 16 | type`), backlog, return code, port, and task name. This packed encoding is what allows the user-space formatter to reconstruct `TCPv4`/`UDPv6` style labels without another map lookup.

## `sources/bcc/libbpf-tools/stat.h`
Local copy of Linux stat mode bits and helper macros (`S_ISREG`, `S_ISDIR`, etc.). It is a portability/support header for tools that need file-type decoding without relying on system headers matching kernel UAPI exactly. No behavior here, just constants and macro ABI.

## `sources/bcc/libbpf-tools/statsnoop.bpf.c`
eBPF side of stat-family syscall tracing. It stages syscall arguments in `values` by TID using `probe_entry()`, then emits a filled `struct event` from `probe_return()` for `statfs`, `newstat`, `statx`, `newfstat`, `newfstatat`, and `newlstat`. Integration hinges on the `enum sys_type` and `INVALID_FD` conventions from `statsnoop.h`; risk-wise, the tool only traces the syscall variants explicitly listed, so coverage is intentionally partial and kernel-tracepoint dependent.

## `sources/bcc/libbpf-tools/statsnoop.c`
User-space front end for stat tracing. It loads the CO-RE skeleton, disables missing tracepoints individually, reconstructs relative paths using `/proc/<pid>/fd` and `/proc/<pid>/cwd`, and prints optional timestamps/syscall names. Important symbols are `sys_names[]`, `proc_fd_pathname()`, and the per-tracepoint autoload gating; the notable study point is that pathname reconstruction is best-effort and inherently racy if the task exits or closes FDs before user space resolves them.

## `sources/bcc/libbpf-tools/statsnoop.h`
Shared stat-trace schema. `enum sys_type` identifies which stat-family syscall fired, and `struct event` carries timestamp, PID, type, return value, comm, optional `fd`/`dirfd`, and copied pathname. This header is the ABI contract for both perf output and user-side syscall-name decoding.

## `sources/bcc/libbpf-tools/syncsnoop.bpf.c`
Small eBPF program that emits an event on entry to several sync-related syscalls. `__syscall()` centralizes event filling (`comm`, `ts_us`, `sys`) and each tracepoint wrapper just passes a different `enum sync_syscalls` value into it. The role is simple syscall presence tracing only; there is no return-value capture or filtering.

## `sources/bcc/libbpf-tools/syncsnoop.c`
User-space loader/printer for sync syscall events. It disables unsupported syscall tracepoints by name, opens a perf buffer, and prints timestamp/command/syscall name using `sys_names[]` from the shared header. The tool is intentionally minimal; study note: output correctness depends entirely on the enum-to-string order staying synchronized with `syncsnoop.h`.

## `sources/bcc/libbpf-tools/syncsnoop.h`
Shared enum and event ABI for sync tracing. `enum sync_syscalls` reserves sentinel min/max values, and `sys_names[]` is a static parallel table indexed by `event.sys`. Risk: there is no bounds check in `syncsnoop.c` before indexing `sys_names[e.sys]`, so enum drift would surface as bad output.

## `sources/bcc/libbpf-tools/syscall_helpers.c`
Utility layer for syscall-number/name mapping. It can dynamically populate `syscall_names` from `ausyscall --dump`, falls back to large compiled-in tables for x86_64 and generic archs, and provides `syscall_name()`/`list_syscalls()`. Biggest visible issue: `syscall_name()` uses `strncpy(buf, name, size - 1)` but never explicitly NUL-terminates `buf`, so callers relying on guaranteed termination are exposed.

## `sources/bcc/libbpf-tools/syscall_helpers.h`
Public interface for syscall-name helpers. It exposes lifecycle (`init_syscall_names`, `free_syscall_names`) and lookup/list operations. Integration role is user-space only, primarily for tools like `syscount` that want readable syscall names.

## `sources/bcc/libbpf-tools/syscount.bpf.c`
eBPF syscall counter/latency collector. `sys_enter` optionally stores start timestamps in `start`; `sys_exit` filters by cgroup/PID/failure/errno, then aggregates into `data` either by syscall number or by process PID and optionally adds latency. Key controls live in rodata (`filter_cg`, `count_by_process`, `measure_latency`, `filter_failed`, `filter_errno`, `filter_pid`); one risk is that `start` entries are never deleted after use, so the latency path keeps per-thread timestamps around until overwritten.

## `sources/bcc/libbpf-tools/syscount.c`
User-space orchestrator for syscall counting. It parses interval/duration/top/cgroup/failure/latency/process/errno modes, resolves syscall names via `syscall_helpers`, loads CO-RE BTF, optionally seeds a cgroup fd map, then periodically drains and sorts the `data` hash map. Important study areas are `read_vals_batch()` vs `read_vals()` fallback logic and the explicit race comment around non-batch delete-based draining.

## `sources/bcc/libbpf-tools/syscount.h`
Shared aggregation value for `syscount`. `struct data_t` holds `count`, optional accumulated `total_ns`, and a process `comm`; `MAX_ENTRIES` sizes the backing maps. This is a value-only schema; the key type is chosen on the BPF side (`pid` or syscall ID).

## `sources/bcc/libbpf-tools/tcpconnect.bpf.c`
eBPF tracer/counter for outbound TCP connects. Entry probes cache `struct sock *` by TID in `sockets`; return probes either emit a perf `event` or increment `ipv4_count`/`ipv6_count` keyed by flow tuple, with optional PID/UID/port filtering and optional source-port capture. Integration depends on port filters being pre-htons’d by user space; study note: the counting and tracing paths share the same connect lifecycle but diverge late in `exit_tcp_connect()`.

## `sources/bcc/libbpf-tools/tcpconnect.c`
User-space loader for `tcpconnect`. It parses PID/UID/port/count/source-port/timestamp/UID-output options, loads CO-RE BTF, configures rodata, then either drains the counting maps once on `SIGINT` or streams perf events. Risks are mostly feature gaps: `--cgroupmap` and `--mntnsmap` are documented but explicitly not implemented, and the count-mode output only prints at shutdown.

## `sources/bcc/libbpf-tools/tcpconnect.h`
Shared flow keys and event ABI for outbound connect tracing. It defines IPv4/IPv6 tuple keys for aggregate maps and a perf `struct event` carrying addresses, task, timestamp, family, PID, UID, and ports. This header is central to both map key compatibility and perf decoding.

## `sources/bcc/libbpf-tools/tcpconnlat.bpf.c`
eBPF latency tracer for TCP connection establishment. It stores `piddata` keyed by `struct sock *` when `tcp_v4_connect`/`tcp_v6_connect` fire, then on `tcp_rcv_state_process` for `TCP_SYN_SENT` computes connection latency and emits an event, with cleanup also on `tcp_destroy_sock`. Key filters are `targ_min_us` and `targ_tgid`; study note: failed or abandoned connects are cleaned indirectly, so the map lifecycle is broader than just successful handshakes.

## `sources/bcc/libbpf-tools/tcpconnlat.c`
User-space front end for connection-latency events. It supports optional minimum-latency positional filtering, PID filtering, timestamp and local-port display, and chooses fentry or kprobe variants depending on kernel support. The main integration role is formatting address families and latency in milliseconds from the shared event struct.

## `sources/bcc/libbpf-tools/tcpconnlat.h`
Shared event schema for connection-latency output. It stores source/destination addresses, `comm`, measured `delta_us`, event timestamp, `tgid`, family, local port, and destination port. Study note: `dport` remains in network byte order and is converted in user space.

## `sources/bcc/libbpf-tools/tcplife.bpf.c`
eBPF program that tracks full TCP connection lifetimes via `sock/inet_sock_set_state`. It records birth timestamps in `birth`, optionally remembers initiating PID/COMM in `idents`, and on transition to `TCP_CLOSE` emits bytes sent/received plus lifespan and endpoint metadata. Risks include concurrent map churn keyed by `struct sock *` and the reliance on state-transition semantics rather than syscall context, which is why `idents` exists.

## `sources/bcc/libbpf-tools/tcplife.c`
User-space CLI for TCP lifetime summaries. It sets PID/family/port filters in rodata, tokenizes local/remote port lists, opens a perf buffer, and prints addresses, ports, KB sent/received, and session duration. Important integration point: port filters are passed as raw `short` values and compared directly against tracepoint fields, so any byte-order expectations must match the kernel event format exactly.

## `sources/bcc/libbpf-tools/tcplife.h`
Shared ABI for lifetime tracking. `struct ident` is the intermediate sock-keyed identity cache, and `struct event` is the emitted summary record with 128-bit address storage, timestamps, byte counters, PID, ports, family, and comm. This header ties the tracepoint-based BPF logic to the formatted session summary.

## `sources/bcc/libbpf-tools/tcppktlat.bpf.c`
eBPF tracer for latency from TCP packet arrival (`tcp_probe`) to user-space pickup (`tcp_rcv_space_adjust`). It keys start times by a socket identity from `get_sock_ident()`, filters by PID/TID/ports/min-latency, and emits through the compat buffer helpers (`reserve_buf`, `submit_buf`). Study note: each socket tracks only one start timestamp, so this measures the latest observed packet-to-consume delay rather than a queue of outstanding packets.

## `sources/bcc/libbpf-tools/tcppktlat.c`
User-space loader for packet-pickup latency. It parses PID/TID/port/timestamp/wide/min-us options, configures rodata, creates a compat ring/perf buffer with `bpf_buffer__new()`, and switches between BTF tracepoints and raw tracepoints with `probe_tp_btf()`. The load error message explicitly documents a dependency on `bpf_get_socket_cookie`, which is the key runtime compatibility risk.

## `sources/bcc/libbpf-tools/tcppktlat.h`
Shared event layout for packet-latency output. It stores IPv4/IPv6 address arrays, `delta_us`, PID/TID, ports, family, and comm. Study note: the include guard has a typo (`__TCPPKGLAT_H`), but it is self-consistent inside this file and therefore harmless locally.

## `sources/bcc/libbpf-tools/tcprtt.bpf.c`
eBPF histogrammer for TCP smoothed RTT sampled at `tcp_rcv_established`. It filters by ports and by either IPv4 or IPv6 addresses, optionally keys histograms by local or remote address, and can accumulate extension stats (`latency`, `cnt`) for averages. The most interesting implementation detail is the manual volatile IPv6 comparison helpers, which avoid the compiler optimizing away rodata checks.

## `sources/bcc/libbpf-tools/tcprtt.c`
User-space CLI for RTT histograms. It parses interval/duration/timestamp/ms/port/address/per-address/extended modes, enforces “IPv4 filter xor IPv6 filter”, selects fentry or kprobe attachment, and periodically prints then clears the histogram map. Integration role is mostly histogram presentation via `print_log2_hist()` and address-key decoding in `print_map()`.

## `sources/bcc/libbpf-tools/tcprtt.h`
Shared histogram key/value schema for RTT aggregation. `struct hist` contains optional sum/count extension fields plus `slots[MAX_SLOTS]`, and `struct hist_key` contains address family plus a fixed 16-byte address key. This is the whole on-wire/on-map ABI for `tcprtt`.

## `sources/bcc/libbpf-tools/tcpstates.bpf.c`
eBPF tracer for TCP state transitions using `sock/inet_sock_set_state`. It optionally filters by local/remote port membership maps and family, maintains per-socket timestamps to compute delta between transitions, and emits an event for every accepted transition. Risk-wise, `timestamps` only tracks the immediately previous state time, so `delta_us` is per-transition duration, not whole-connection age.

## `sources/bcc/libbpf-tools/tcpstates.c`
User-space loader/printer for TCP state changes. It parses timestamp/family/wide/local-port/remote-port options, pushes selected port numbers into BPF hash maps after load, and formats state names using `tcp_states[]`. One visible concern is argument parsing: `strtok(arg, ",")` mutates the original option string while a `strdup` copy is kept for later, so the validation pass and the map-population pass work on different buffers by design.

## `sources/bcc/libbpf-tools/tcpstates.h`
Shared event ABI for TCP state transitions. It carries 128-bit source/destination address storage, socket address, timestamp, transition delta, PID, old/new states, family, ports, and task name. This header is what lets the user-space formatter reconstruct both narrow and wide display modes.

## `sources/bcc/libbpf-tools/tcpsynbl.bpf.c`
eBPF histogrammer for SYN backlog usage. On `tcp_v4_syn_recv_sock`/`tcp_v6_syn_recv_sock` it reads `sk_max_ack_backlog` and current `sk_ack_backlog`, then increments a log2 histogram keyed by the maximum backlog. Integration is simple and self-contained; the output is a per-listener-capacity distribution rather than per-socket identity.

## `sources/bcc/libbpf-tools/tcpsynbl.c`
User-space controller for SYN backlog histograms. It parses family/timestamp/interval/count options, enables exactly the desired v4/v6 and fentry/kprobe program variants, then periodically prints and clears the histogram map. Study note: `disable_all_progs()` plus `set_autoload_prog()` is the core attach-selection pattern here.

## `sources/bcc/libbpf-tools/tcpsynbl.h`
Shared histogram schema for SYN backlog summaries. `MAX_SLOTS` fixes the log2 bucket count and `struct hist` is the map value. No other shared state exists.

## `sources/bcc/libbpf-tools/tcptop.bpf.c`
eBPF traffic aggregator for active TCP sessions. It attaches to `tcp_sendmsg` and `tcp_cleanup_rbuf`, filters by cgroup/PID/family, and accumulates bytes sent/received in `ip_map` keyed by PID/COMM/local+remote tuple. A visible risk is non-atomic mutation of shared `traffic_t` values in a normal hash map, so hot flows can lose increments under concurrency.

## `sources/bcc/libbpf-tools/tcptop.c`
User-space sampler for `tcptop`. It parses PID/cgroup/family/summary/clear/sort/rows/interval options, optionally seeds a cgroup fd map, periodically dumps and sorts `ip_map`, prints IPv4 first and then IPv6, and deletes map contents between windows. Notable study points are the adaptive PID column width from `/proc/sys/kernel/pid_max` and the leftover debug print of `bpf_map__fd`, which looks like development noise.

## `sources/bcc/libbpf-tools/tcptop.h`
Shared key/value schema for per-session traffic accounting. `struct ip_key_t` stores addresses, PID, task name, ports, and family; `struct traffic_t` stores sent/received byte totals. This header defines the exact hash-map ABI consumed by `tcptop.c`.

## `sources/bcc/libbpf-tools/tcptracer.bpf.c`
eBPF tracer for TCP connect/accept/close events. It uses `sockets` (TID -> `sock *`) to bridge kprobe entry/return, `tuplepid` to remember the initiating process across later `tcp_set_state`, and emits `TCP_EVENT_TYPE_CONNECT`, `ACCEPT`, and `CLOSE` records via `events`. The key study point is correlation logic: `tcp_set_state` does not run in the original process context, so the tuple-to-pid map is the critical integration mechanism.

## `sources/bcc/libbpf-tools/tcptracer.c`
User-space loader/printer for `tcptracer`. It supports PID/UID filters plus optional timestamp/UID output, ensures CO-RE BTF, streams perf-buffer events, and renders event type as `C`/`A`/`X`. Like `tcpconnect`, the documented `--cgroupmap`/`--mntnsmap` options are not implemented and only warn.

## `sources/bcc/libbpf-tools/tcptracer.h`
Shared event ABI for TCP tracer output. It defines the event type enum and an event struct with address unions, task, timestamp, family, PID, UID, netns, ports, and type. This file is the schema boundary between multi-probe kernel correlation and user-space display.

## `sources/bcc/libbpf-tools/trace_helpers.c`
Large user-space support library for many tools. It covers kernel symbol loading/resolution (`ksyms`), user-space DSO/symbol resolution (`syms`), partition parsing, histogram printers, time/load helpers, and capability probes such as `fentry_can_attach`, `kprobe_exists`, `tracepoint_exists`, `probe_tp_btf`, and `probe_ringbuf`. Main risks are complexity and host dependence: it shells out to procfs/debugfs, creates temporary vDSO files, and does a lot of manual ELF parsing, so this file is a major portability and maintenance surface.

## `sources/bcc/libbpf-tools/trace_helpers.h`
Public interface for the helper library. It defines symbol/partition cache types, histogram printers, kernel feature probes, conversion helpers, and timestamp/loadavg helpers. Integration role is broad: many tools in this directory depend on this header instead of reimplementing attach probing and formatting utilities.

## `sources/bcc/libbpf-tools/uprobe_helpers.c`
User-space helpers for locating binaries/libraries and resolving ELF function offsets for uprobe attachment. It can resolve `/proc/<pid>/exe`, scan `/proc/<pid>/maps` for a loaded library, shell out to `which`, open ELF files, and translate symbol virtual addresses to file offsets. Risks are mostly operational: library lookup is heuristic, `which` introduces shell dependence, and only ELF `STT_FUNC` symbols are considered.

## `sources/bcc/libbpf-tools/uprobe_helpers.h`
Header for uprobe path/ELF helpers. It exposes binary/library resolution and ELF open/close/offset APIs used by symbol-resolution utilities. This is user-space infrastructure only; no shared kernel ABI lives here.

## `sources/bcc/libbpf-tools/vfsstat.bpf.c`
eBPF counter for selected VFS operations. It increments BSS array `stats[S_MAXSTAT]` on `vfs_read`, `vfs_write`, `vfs_fsync`, `vfs_open`, `vfs_create`, `vfs_unlink`, `vfs_mkdir`, and `vfs_rmdir`, with both kprobe and fentry variants compiled in. The design is intentionally minimal: no filtering, just global rate counting.

## `sources/bcc/libbpf-tools/vfsstat.c`
User-space driver for periodic VFS call-rate output. It parses optional interval/count, ensures CO-RE BTF, chooses fentry or kprobe mode, relies on mmap’ed BSS (`skel->bss->stats`), and prints per-second rates by atomically zeroing counters in user space. Study note: this is one of the simplest examples of BSS-backed telemetry in the set.

## `sources/bcc/libbpf-tools/vfsstat.h`
Shared enum for VFS statistic indices. `enum stat_types` defines the slot order used by both BPF increments and user-space column labels. Layout stability matters because the BPF side writes directly into a raw BSS array indexed by these constants.

## `sources/bcc/libbpf-tools/wakeuptime.bpf.c`
eBPF blocked-time aggregator keyed by waker kernel stack. It records off-CPU start timestamps on `sched_switch`, computes blocked time when `sched_wakeup` fires, filters by PID/time bounds/user-thread-only mode, captures a kernel stack id into `stackmap`, and accumulates total blocked nanoseconds in `counts`. The integration model is stack-centric rather than event-stream-centric: user space reads maps after the run instead of consuming perf events.

## `sources/bcc/libbpf-tools/wakeuptime.c`
User-space front end for blocked-time stacks. It parses PID/user-thread/stack-depth/storage-size/min/max/duration options, sizes the `stackmap` before load, sleeps for the requested duration, then resolves stored kernel IPs via `ksyms__map_addr()` and prints each target/waker stack aggregate. Main risks are configurability and output volume: large stack depth/storage settings directly affect map sizing and later symbol-resolution cost.

## `sources/bcc/libbpf-tools/wakeuptime.h`
Shared key schema for wakeup-time aggregation. `struct key_t` contains the waking task name, blocked target name, and kernel stack id; the map value is just a `u64` total blocked time. This header is the ABI link between the BPF aggregation key and the post-run user-space printer.
