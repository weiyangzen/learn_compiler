## `sources/bcc/tools/shmsnoop.py`
- Purpose: traces SysV shared-memory syscalls (`shmget`, `shmat`, `shmdt`, `shmctl`) with entry arguments captured in eBPF and return values emitted on kretprobe.
- Important symbols: `val_t` carries syscall-specific args plus `id/ts/ret/comm`; `infotmp` caches entry state by `pid_tgid`; `events` is the perf buffer; Python decoders `shmflg_str()`, `shmctl_cmd()`, `sys_name()`.
- Dependencies/config: BCC `BPF`/`ArgString`, kernel syscall symbol resolution via `get_syscall_fnname()` and `ksymname()`, optional PID/TID/name/duration/timestamp filters.
- Integration role: userland builds C text with inline `FILTER`, attaches each syscall only if the symbol exists, then formats syscall-specific argument output.
- Risks/study notes: relies on kprobe-able syscall entrypoints and manual flag tables; name filter is post-capture in Python; no lost-event handling beyond map miss checks.

## `sources/bcc/tools/slabratetop.py`
- Purpose: periodic top-style summary of `kmem_cache_alloc()` activity, aggregated by slab cache name and total allocated bytes.
- Important symbols: BPF `counts` map keyed by `info_t{name}` with `val_t{count,size}`; `kprobe__kmem_cache_alloc` reads `cachep->name` and `cachep->size`.
- Dependencies/config: BCC batch map ops detection, `/proc/loadavg`, `subprocess.call("clear")`; hard stop for Linux `6.8+`; embeds compatibility structs/workarounds for hidden slab internals on older kernels.
- Integration role: this is a compatibility-heavy BCC tool bridging kernel allocator internals to a simple per-cache rate dashboard.
- Risks/study notes: tightly coupled to unstable kernel slab definitions; the large embedded compatibility block is the main maintenance hotspot; output is per-interval and clears the map each round.

## `sources/bcc/tools/sofdsnoop.py`
- Purpose: traces file descriptors transferred over Unix sockets using `SCM_RIGHTS`, for both send and receive paths.
- Important symbols: `val_t` includes `action`, socket fd, count, up to `MAX_FD=10` descriptors, timestamp, and comm; BPF maps `detach_ptr` and `sock_fd` correlate recv/sendmsg state; macro-unrolled `SEND_260` chunks emit multiple events for large descriptor sets.
- Dependencies/config: hooks syscall `sendmsg`/`recvmsg` plus kernel helpers `__scm_send` and `scm_detach_fds`; userland resolves fd targets through `/proc/<tid>/fd/<fd>`.
- Integration role: mixes syscall-level socket-fd capture with ancillary-data parsing inside kernel helpers to show the actual descriptors moved.
- Risks/study notes: only first 10 fds per emitted event and unrolled batches cap practical coverage; `/proc` path resolution is race-prone and uses TID-scoped lookups that may return `N/A`; filtering is compiled into BPF and name filtering is post-event.

## `sources/bcc/tools/softirqs.py`
- Purpose: summarizes softirq activity either as counts, cumulative time, or log2 histograms.
- Important symbols: `start` map keyed by `{pid,cpu}` to store entry timestamp/vector; `dist` histogram keyed by `{vec,slot}`; `vec_to_name()` mirrors kernel softirq names.
- Dependencies/config: uses `irq:softirq_entry` and `irq:softirq_exit` tracepoints; CLI mutually excludes `--events` from time-based modes; optional CPU filter is compiled into the BPF program.
- Integration role: one script covers three modes by substituting either count-only or timing tracepoint bodies and either histogram or sum storage.
- Risks/study notes: time accounting is keyed by current `pid_tgid` plus CPU, so odd nesting/missed exits show up as “missed start”; softirq name table is hard-coded and must track kernel additions manually.

## `sources/bcc/tools/softirqslower.py`
- Purpose: emits individual softirq latency events above a threshold instead of interval summaries.
- Important symbols: per-CPU arrays `raise` and `entry` store `counter{ts,not_first}` by softirq vector; stages are `SOFTIRQ_ENTRY` and `SOFTIRQ_EXIT`; `event_collect()` sends `data{stage,vec,cpu,delta_ns,task}`.
- Dependencies/config: raw tracepoints `softirq_raise`, `softirq_entry`, `softirq_exit`; optional CPU filter and mandatory threshold substitution through `DELTA_FILTER`.
- Integration role: complements `softirqs.py` by surfacing outliers with per-event context rather than aggregates.
- Risks/study notes: TODO branches for duplicate/missed events are unimplemented; first observed event per vector is special-cased with `not_first`; stage labels are positional and must stay aligned with the enum.

## `sources/bcc/tools/solisten.py`
- Purpose: traces `inet_listen()` calls for stream sockets and prints address, port, backlog, PID, and optionally netns.
- Important symbols: `listen_evt_t` packs timestamp, pid, backlog, netns, `proto` field, local port/address, and task; filters are string-substituted as `##FILTER_PID##` and `##FILTER_NETNS##`.
- Dependencies/config: BCC kprobe on `inet_listen`, kernel net namespace support via `CONFIG_NET_NS`, Python address decoding with `inet_ntop`.
- Integration role: a simple listen-event example tool useful for detecting when a service actually starts accepting.
- Risks/study notes: `proto` packs `family << 16 | SOCK_STREAM`, while userland decodes low bits as socket type and high bits as family; it works, but the naming (`proto_family`/`proto_type`) is inverted and easy to misread.

## `sources/bcc/tools/sslsniff.py`
- Purpose: captures plaintext buffers on SSL/TLS library read/write calls and optionally handshake latency across OpenSSL, GnuTLS, and NSS.
- Important symbols: `probe_SSL_data_t` with timestamp, delta, pid/tid/uid, len, direction (`rw`), comm, and inline buffer; maps `start_ns` and `bufs`; perf outputs `perf_SSL_rw` and `perf_SSL_do_handshake`.
- Dependencies/config: uprobes/uretprobes on library symbols, `--extra-lib` validator, optional hexdump/latency/UID/TID/comm filters; extra DNS-like library discovery is not used here.
- Integration role: library-agnostic TLS plaintext sniffer built by reusing one BPF program and multiple symbol-attachment helpers.
- Risks/study notes: handshake probing inside `attach_openssl()` hardcodes `name="ssl"` instead of the passed `lib`, so extra OpenSSL library paths do not fully participate; `start_ns` is shared between data and handshake timing and keyed only by TID; captured buffers are truncated to `--max-buffer-size`.

## `sources/bcc/tools/stackcount.py`
- Purpose: counts matching events grouped by captured kernel/user stack traces, across kprobes, uprobes, tracepoints, and USDT probes.
- Important symbols: `Probe` parses patterns (`p`, `t`, `u` forms), builds BPF text with `counts` and `stack_traces`, and optionally enables USDT probes with per-probe generated function names; `Tool` handles formatting, folded output, timestamps, durations, and filters.
- Dependencies/config: BCC `BPF` and `USDT`, regex or wildcard matching, optional PID/CPU filter for kernel probes, optional per-PID aggregation.
- Integration role: this is the generic stack-aggregation utility in the toolset, not tied to one subsystem.
- Risks/study notes: stack trace capacity is fixed at 1024 ids; user symbolization depends on the stored pid; latency is not involved despite interval output; no explicit cleanup for the latency-free `start` equivalent because counting is map-only.

## `sources/bcc/tools/stacksnoop.lua`
- Purpose: Lua/BCC equivalent of a “print a kernel stack on every hit” tool for one kernel function.
- Important symbols: BPF `stack_traces` and `events`, `trace_stack()` capturing `stack_id`, pid, and comm; Lua side resolves frames with `BPF.SymbolCache`.
- Dependencies/config: `bcc-lua`, `ffi`, argparse helper in `utils`, kprobe attachment to the requested function.
- Integration role: demonstrates the Lua bindings for perf buffers and stack-trace walking.
- Risks/study notes: the embedded C line `data.stack_id = stack_traces.get_stackid(ctx, 0),` appears to have a trailing comma instead of a semicolon, which looks like a compile-time bug; PID filter returns bare `return;` in C, unlike the rest of the codebase’s `return 0`.

## `sources/bcc/tools/statsnoop.py`
- Purpose: traces multiple `stat`-family syscalls and prints pathname, return/error, and optional syscall name/timestamp.
- Important symbols: enum `sys_type`, entry cache `infotmp` keyed by TID with `val_t{fname,type}`, return event `data_t`; `try_attach_syscall_probes()` conditionally attaches per actual syscall symbol.
- Dependencies/config: BCC syscall symbol resolution, Python-side failed-only and sysname formatting.
- Integration role: broadens older single-syscall tracing to multiple stat variants while staying architecture-tolerant by probing only existing entrypoints.
- Risks/study notes: pathname is copied on return from the saved user pointer, so very short-lived invalid pointers or mutation between entry/exit could affect output; return column label still says `FD` even though stat syscalls return status, not descriptors.

## `sources/bcc/tools/swapin.py`
- Purpose: counts swap-in events by process and prints interval snapshots.
- Important symbols: `counts` hash keyed by `{pid,comm}`; `trace_swap_read()` increments on each `swap_readpage` or `swap_read_folio`.
- Dependencies/config: BCC kprobe attachment falls back between `swap_readpage` and `swap_read_folio`; batch-delete support is used if available.
- Integration role: very small process-level VM pressure counter.
- Risks/study notes: the BPF source is passed inline to `BPF(text=...)`, but the debug/`--ebpf` path tries to print `bpf_text`, which is undefined and would raise `NameError`; no filtering options beyond interval/count.

## `sources/bcc/tools/syncsnoop.py`
- Purpose: traces sync-related syscalls and prints time, comm, and syscall name.
- Important symbols: enum `sync_syscalls`, helper `__syscall()`, perf `events`, `sys_names` tuple used for userland decoding.
- Dependencies/config: raw BCC `attach_kprobe` calls against syscall fnnames for `sync`, `fsync`, `fdatasync`, `msync`, `sync_file_range`, and `syncfs`; `printb` for mixed bytes/text output.
- Integration role: basic “which process is syncing” syscall tracer spanning several related APIs.
- Risks/study notes: no existence checks before attaching syscall probes, unlike some other scripts; `EventType` class members are tuples due to trailing commas but the class is unused.

## `sources/bcc/tools/syscount.py`
- Purpose: summarizes syscall counts or cumulative latencies, optionally filtered by pid/tid/ppid/failure/errno/syscall, and can also execute a command then trace it.
- Important symbols: BPF `data` map keyed by syscall id or pid; optional `start` map for latency mode; Python helpers `handle_errno()`, `print_count_stats()`, `print_latency_stats()`, `agg_colval()`.
- Dependencies/config: tracepoints `raw_syscalls:sys_enter/sys_exit`; BCC helpers `run_cmd`, `cmd_ready`, `cmd_exited`; syscall name tables from `bcc.syscall`.
- Integration role: one of the more central generic observability tools, serving both top-like summaries and targeted command tracing.
- Risks/study notes: in latency mode `start` entries are looked up but never deleted on exit, so stale TID keys can accumulate over time; `--exec` and `-p` are intentionally mutually exclusive because exec injects its own PID filter.

## `sources/bcc/tools/tclcalls.sh`
- Purpose: shell wrapper invoking `lib/ucalls.py` with `-l tcl`.
- Important symbols/config: `lib=$(dirname $0)/lib`; forwards all user arguments via `"$@"`.
- Dependencies: external `lib/ucalls.py` in the tool tree.
- Integration role: language-specific convenience entrypoint for Tcl call tracing.
- Risks/study notes: no path validation or quoting around `dirname $0` assignment; behavior is entirely delegated.

## `sources/bcc/tools/tclflow.sh`
- Purpose: shell wrapper invoking `lib/uflow.py` with Tcl mode.
- Important symbols/config: same `lib=$(dirname $0)/lib` pattern and full argument forwarding.
- Dependencies: external `lib/uflow.py`.
- Integration role: thin alias for Tcl function-flow tracing.
- Risks/study notes: wrapper only adds `-l tcl`; all semantics live in the delegated Python tool.

## `sources/bcc/tools/tclobjnew.sh`
- Purpose: shell wrapper invoking `lib/uobjnew.py` with Tcl mode.
- Important symbols/config: identical wrapper structure to the other Tcl shims.
- Dependencies: external `lib/uobjnew.py`.
- Integration role: command-name compatibility layer for Tcl object-allocation/new-object tracing.
- Risks/study notes: no independent logic to study beyond argument forwarding.

## `sources/bcc/tools/tclstat.sh`
- Purpose: shell wrapper invoking `lib/ustat.py` with Tcl mode.
- Important symbols/config: identical `lib` path construction and passthrough args.
- Dependencies: external `lib/ustat.py`.
- Integration role: Tcl-specific statistics wrapper.
- Risks/study notes: wrapper assumes relative layout under `tools/lib`.

## `sources/bcc/tools/tcpaccept.py`
- Purpose: traces successful TCP accepts by instrumenting `inet_csk_accept()` and emits local/remote addresses and ports.
- Important symbols: separate `ipv4_data_t` / `ipv6_data_t`; protocol extraction workaround `##GET_SK_PROTOCOL##`; container filters prepended by `filter_by_containers(args)`.
- Dependencies/config: BCC kretprobe on `inet_csk_accept`, optional PID/port/IP-family/cgroup/mntns filters, `printb` formatting.
- Integration role: connection-accept event tracer for server-side TCP activity.
- Risks/study notes: depends on fragile socket-struct field layout; protocol-reading fallback uses offset heuristics around `sk_protocol`/`sk_gso_max_segs`; only emit path is return probe, so failed accepts are naturally excluded.

## `sources/bcc/tools/tcpcong.py`
- Purpose: measures time spent in TCP congestion-control states per flow, either as per-flow totals or histograms.
- Important symbols: `ipv4_stat`/`ipv6_stat` maps with `data_val_t{...last_ts,last_cong_stat}`; optional `dist` histogram keyed by congestion state and slot; three backend strategies: `tcp:tcp_cong_state_set` tracepoint, kfunc probes, or kprobes with sock caching.
- Dependencies/config: port-range filters are compiled in; runtime selects tracepoint support and kfunc support; uses manual bitfield decoding near `icsk_retransmits` when no tracepoint is available.
- Integration role: newer, compatibility-heavy TCP state-duration tool that tries multiple kernel instrumentation paths.
- Risks/study notes: the manual congestion-state extraction is fragile; durations are only added on state transitions, so time in the current state at snapshot time is not flushed; per-interval `clear()` discards ongoing accumulated state history after print.

## `sources/bcc/tools/tcpconnect.py`
- Purpose: traces outbound TCP connect attempts or counts them by flow, with optional DNS correlation.
- Important symbols: `currsock` caches `tid -> sock*`; perf outputs `ipv4_events`/`ipv6_events`; count maps `ipv4_count`/`ipv6_count`; optional DNS program tracks UDP port 53 responses in `dns_events`.
- Dependencies/config: kprobes/kretprobes on `tcp_v4_connect` and `tcp_v6_connect`; optional container filtering, PID/UID/family/port filters; DNS mode requires `dnslib` and `cachetools`.
- Integration role: client-side TCP connection tracer with a heuristic side-channel for likely DNS names.
- Risks/study notes: DNS correlation is best-effort and response-based, not definitive request/flow matching; failed connects are dropped on nonzero return before socket fields are read; `-c/--count` and `-d/--dns` are intentionally incompatible.

## `sources/bcc/tools/tcpconnlat.py`
- Purpose: traces connect latency from `tcp_v{4,6}_connect` entry until `tcp_rcv_state_process` observes handshake completion.
- Important symbols: `start` map from `sock*` to `info_t{ts,pid,task}`; emit structs include `delta_us`; optional minimum-latency compile-time filter via `MIN_LATENCY`.
- Dependencies/config: kprobes on `tcp_v4_connect`, `tcp_v6_connect`, and `tcp_rcv_state_process`; PID and family filters; optional LPORT display.
- Integration role: active-connect latency tracer focused on successful handshakes.
- Risks/study notes: start entries are only deleted on emit, so failed/aborted connects can leave stale sockets in the map; completion relies on a specific TCP state path and is explicitly described as a kprobe-era workaround pending tracepoints.

## `sources/bcc/tools/tcpdrop.py`
- Purpose: traces TCP packet drops in the kernel, including socket state, TCP flags, stack trace, and drop reason where available.
- Important symbols: `__trace_tcp_drop()` normalizes both kprobe (`tcp_drop`) and `skb:kfree_skb` tracepoint paths; `stack_traces` map; large Python `drop_reasons` table decodes numeric reasons.
- Dependencies/config: BCC stack-trace support, optional IPv4/IPv6 filters, optional netns filter by inode or by another process’s netns.
- Integration role: lower-level TCP failure diagnosis tool connecting drop sites to kernel stack context.
- Risks/study notes: if `tcp_drop()` is unavailable it falls back to `skb:kfree_skb`, but only when the tracepoint exposes `reason`; IPv6 address reporting comes from the socket rather than parsing an IPv6 header out of the skb; stack capture is relatively expensive.

## `sources/bcc/tools/tcplife.lua`
- Purpose: Lua/BCC version of TCP session lifespan tracing with bytes sent/received and connection duration.
- Important symbols: BPF maps `birth` and `whoami`; one probe on `tcp_set_state`; Lua printers decode packed `ports`, timestamps, and IPv4/IPv6 addresses.
- Dependencies/config: `bcc-lua`, `ffi`, `bit`, libc `inet_ntop`/`ntohs`; CLI supports time/timestamp/csv/wide/pid/port filters.
- Integration role: parallel implementation of the Python `tcplife` idea for the Lua frontend.
- Risks/study notes: embedded BPF contains `bpf_trace_printk("tcp_set_stat");`, which is noisy and costly if left enabled; Lua printing code references `arg.csv` instead of the script’s `arg_csv` flag, which looks like a runtime bug in timestamp+CSV paths.

## `sources/bcc/tools/tcplife.py`
- Purpose: traces full TCP session lifespan and throughput summary on close, using a tracepoint when available and falling back to `tcp_set_state` kprobe otherwise.
- Important symbols: `birth` map stores start timestamp by `sock*`; `whoami` caches pid/comm on `SYN_SENT` or `LAST_ACK`; output structs carry packed ports, rx/tx bytes, span, and comm.
- Dependencies/config: `sock:inet_sock_set_state` preferred over kprobe; PID/localport/remoteport/family filters are substituted into the program; supports wide/csv/time/timestamp output.
- Integration role: long-lived session summary tool, not per-packet tracing, so lower overhead than send/recv probes.
- Risks/study notes: PID/comm attribution is explicitly “best effort”; birth timestamps are recorded before PID filtering because early states may not have reliable task context; filter code deletes `birth` on rejected ports to avoid stale entries.

## `sources/bcc/tools/tcpretrans.py`
- Purpose: traces or counts TCP retransmissions, and optionally tail-loss probes.
- Important symbols: type constants `RETRANSMIT` and `TLP`; tracepoint path for `tcp:tcp_retransmit_skb`; kprobe path `trace_event()` for retransmits and optional `tcp_send_loss_probe`; count maps keyed by full flow.
- Dependencies/config: BCC `tcp` helpers for state strings, optional sequence-number output, family filters, count mode vs live event mode.
- Integration role: retransmission-focused network health tool with tracepoint-first design and kprobe fallback/extensions.
- Risks/study notes: tracepoint mode covers retransmits only; `-l` adds an extra kprobe for TLP attempts; count output is printed only on Ctrl-C and maps are never interval-flushed.

## `sources/bcc/tools/tcprtt.py`
- Purpose: summarizes TCP smoothed RTT (`srtt_us`) as histograms, optionally grouped by local or remote address and optionally with an average-extension map.
- Important symbols: histogram `hist_srtt` keyed by `{addr,slot}` and auxiliary `latency` map keyed by `addr`; `trace_tcp_rcv()` samples `tcp_sock->srtt_us >> 3` on `tcp_rcv_established`.
- Dependencies/config: many inline filters for ports, addresses, and family; optional milliseconds conversion, timestamped interval loop, and average extension.
- Integration role: passive RTT observer sampling established-connection receive path.
- Risks/study notes: address-grouped mode stores `addr` as `u64` and prints with IPv4 formatting, so “by address” aggregation is effectively IPv4-centric even though family filters allow IPv6 traffic; averages are interval-local because `latency` is cleared after each print.

## `sources/bcc/tools/tcpstates.py`
- Purpose: traces every TCP state transition with per-socket elapsed time in the previous state.
- Important symbols: `last` map from `sock*` to previous timestamp; per-event structs include `skaddr`, addresses, ports, old/new state, pid, comm, and `span_us`; optional `journal_fields()` maps events into systemd journal entries.
- Dependencies/config: prefers `sock:inet_sock_set_state` tracepoint, otherwise kprobe `tcp_set_state`; supports time/timestamp/wide/csv/journal/port/family filters.
- Integration role: transition-by-transition session-state timeline tool, more granular than `tcplife`.
- Risks/study notes: pid/comm are taken from the current context at transition time, which may not always represent the application that created the socket; journal logging depends on `systemd.journal` and adds custom `OBJECT_*` fields.

## `sources/bcc/tools/tcpsubnet.py`
- Purpose: aggregates bytes sent by TCP destination subnet, with user-provided or default subnet buckets.
- Important symbols: generated BPF branches from `generate_bpf_subnets()` compare `dst & mask`; `ipv4_send_bytes` is keyed by subnet index; Python `parse_subnets()` validates CIDR strings and `formatFn` rescales units.
- Dependencies/config: kprobe on `tcp_sendmsg`, JSON or plain output, interval loop, IPv4-only subnet parsing.
- Integration role: a specialized summary view built on top of TCP send events rather than full flow tracking.
- Risks/study notes: classification is first-match only because of `categorized`, so subnet ordering matters; only IPv4 destinations are handled; dynamic BPF code generation is the core mechanism to study.

## `sources/bcc/tools/tcpsynbl.py`
- Purpose: shows the distribution of current SYN backlog occupancy relative to maximum backlog.
- Important symbols: histogram `dist` keyed by `{backlog, slot}` where `backlog` is `sk_max_ack_backlog` and `slot` is `log2(sk_ack_backlog)`.
- Dependencies/config: simple kprobe on `tcp_v4_syn_recv_sock` and/or `tcp_v6_syn_recv_sock`; prints once on Ctrl-C.
- Integration role: minimal backlog-pressure inspection tool for listening sockets.
- Risks/study notes: no PID/port filtering and no interval mode; it measures the listen socket backlog seen at SYN-recv socket creation time, not application accept latency directly.

## `sources/bcc/tools/tcptop.py`
- Purpose: top-like per-session TCP throughput summary for send and receive bytes.
- Important symbols: `sock_send`/`sock_recv` maps correlate kfunc entry with kretfunc size/ret values; per-family hash maps accumulate bytes keyed by pid/comm/local+remote addresses and ports; Python merges send/recv tables into `TCPSessionKey`.
- Dependencies/config: requires kfunc/kretfunc probes on `tcp_sendmsg` and `tcp_recvmsg`; optional PID/family/container filters; `/proc/loadavg` summary and screen clearing.
- Integration role: continuous throughput dashboard for live TCP traffic, newer than older kprobe-only variants.
- Risks/study notes: header comments say Linux `>5.5` only, and the implementation assumes kfunc support rather than probing/falling back; interval output clears maps each round, so only per-interval throughput is retained.
