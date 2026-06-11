## `sources/bcc/examples/cpp/pyperf/PyPerfBPFProgram.cc`
- Purpose: embeds the eBPF C program used by the C++ `pyperf` example to sample Python stacks from running CPython processes via perf events and tail calls.
- Key symbols/config: duplicated ABI constants and structs (`OffsetConfig`, `PidData`, `Symbol`, `Event`) must stay layout-compatible with user space; maps are `state_heap`, `symbols`, `pid_config`, `progs`, `events`; `NUM_CPUS`, `__SYMBOLS_SIZE__`, and `PYTHON_STACK_PROG_IDX` are compile-time CFLAGS injected by user space.
- Integration/risk/study notes: `on_event()` resolves TLS/GIL/thread-state metadata, then `read_python_stack()` walks frames in bounded batches (`PYTHON_STACK_FRAMES_PER_PROG`, `PYTHON_STACK_PROG_CNT`) using a prog-array tail call; implementation is tightly coupled to CPython 3.6 offsets and glibc `pthread` internals (`0x310`, `0x10`, `0x08`), so Python/runtime/libc drift or unsupported arches will silently degrade or misread state.

## `sources/bcc/examples/cpp/pyperf/PyPerfDefaultPrinter.cc`
- Purpose: default sample consumer that resolves Python symbol IDs and prints sampled stacks plus optional thread/GIL diagnostics.
- Key symbols/config: sentinel strings (`[Lost Symbol]`, `[Truncated Stack]`, `[Stack Error]`, `[Non-Python Code]`) and three `std::map<int,const char*>` lookup tables decode enum values from `PyPerfType.h`.
- Integration/risk/study notes: depends on `PyPerfUtil::getSymbolMapping()` and `PyPerfSample`; treats `THREAD_STATE_THIS_THREAD_NULL`/`THREAD_STATE_BOTH_NULL` as non-Python stacks, counts lost symbols/truncated samples, and uses `.at()` on state maps, so enum skew between kernel/user definitions would throw rather than degrade.

## `sources/bcc/examples/cpp/pyperf/PyPerfDefaultPrinter.h`
- Purpose: declares the concrete `PyPerfSampleProcessor` implementation used for terminal output.
- Key symbols/config: constructor stores three booleans controlling optional display of GIL, thread-state, and pthread-ID diagnostics.
- Integration/risk/study notes: trivial adapter layer; behavior is entirely driven by `processSamples()` in the `.cc` file and the enum/string tables there.

## `sources/bcc/examples/cpp/pyperf/PyPerfLoggingHelper.cc`
- Purpose: minimal verbosity-gated logging helper for the C++ pyperf example.
- Key symbols/config: global `setVerbosityLevel`; `setVerbosity()` mutates it; `logInfo()` exits early if requested log level is above the configured threshold and otherwise writes to `stderr` via `vfprintf`.
- Integration/risk/study notes: no locking or formatting wrappers; safe enough for example code but process-global and not thread-aware.

## `sources/bcc/examples/cpp/pyperf/PyPerfLoggingHelper.h`
- Purpose: exposes the verbosity API used by `PyPerfUtil.cc` and related code.
- Key symbols/config: just `setVerbosity(uint64_t)` and `logInfo(uint64_t, const char*, ...)`.
- Integration/risk/study notes: header is intentionally small; all behavior is in the implementation.

## `sources/bcc/examples/cpp/pyperf/PyPerfSampleProcessor.h`
- Purpose: abstract processing interface for post-profile sample handling.
- Key symbols/config: pure virtual `processSamples(const std::vector<PyPerfSample>&, PyPerfUtil*)`.
- Integration/risk/study notes: lets `PyPerfUtil::profile()` stay output-format agnostic; no virtual destructor is declared, so owning via base pointer would need care.

## `sources/bcc/examples/cpp/pyperf/PyPerfType.h`
- Purpose: shared user-space ABI/types for the pyperf example; mirrors the embedded BPF-side constants and structs.
- Key symbols/config: stack/GIL/thread/pthread enums; fixed-size structs `OffsetConfig`, `PidData`, `Symbol`, `Event`; `PyPerfSample` converts raw perf-buffer `Event` into C++ strings/vector IDs.
- Integration/risk/study notes: this file must stay bitwise aligned with the C string in `PyPerfBPFProgram.cc`; `PyPerfSample` ignores its `rawSize` parameter and trusts `stack_len`, so malformed events could overrun logical expectations if layouts diverge.

## `sources/bcc/examples/cpp/pyperf/PyPerfUtil.cc`
- Purpose: orchestrates pyperf lifecycle: compile/load BPF, discover Python processes, populate per-PID metadata, poll samples, and symbolize Python frame IDs.
- Key symbols/config: compile flags (`-DNUM_CPUS`, `-D__SYMBOLS_SIZE__`, `-DPYTHON_STACK_PROG_IDX`), fixed table/function names (`pid_config`, `progs`, `events`, `on_event`, `read_python_stack`), and hard-coded Python target `libpython3.6`.
- Integration/risk/study notes: depends on BCC C++ APIs plus `bcc_elf`, `bcc_proc`, `bcc_syms`; process discovery walks `/proc`, module scanning finds `libpython3.6`, ELF symbol lookup resolves `autoTLSkey`, `_PyThreadState_Current`, `gil_locked`, `gil_last_holder`; this is intentionally version-specific and brittle, and the logging lines in `tryTargetPid()` print `current_state_addr` even for other symbols, which looks like a copy/paste bug in diagnostics only.

## `sources/bcc/examples/cpp/pyperf/PyPerfUtil.h`
- Purpose: public interface for the pyperf utility class.
- Key symbols/config: `PyPerfResult` enum encodes init/profile failure points; stores `ebpf::BPF`, accumulated `samples_`, sample/loss counters, and an `initCompleted_` guard.
- Integration/risk/study notes: `init()` is required before `profile()`; symbolization and PID targeting remain private implementation details.

## `sources/bcc/examples/hello_world.py`
- Purpose: smallest Python BCC example; attaches a kprobe to `sys_clone` and prints “Hello, World!” via trace pipe.
- Key symbols/config: inline one-function BPF program passed as `text=...`; uses BCC’s `kprobe__<symbol>` naming shortcut and immediate `.trace_print()`.
- Integration/risk/study notes: kernel symbol naming varies (`__x64_sys_clone` comment notes this), so portability depends on architecture/kernel conventions.

## `sources/bcc/examples/local_storage/inode_storage.py`
- Purpose: demonstrates BPF local inode storage from an LSM hook.
- Key symbols/config: `BPF_INODE_STORAGE(inode_storage_map, int)` map; `LSM_PROBE(inode_rename, ...)` uses `inode_storage_get(..., BPF_LOCAL_STORAGE_GET_F_CREATE)` on `old_dentry->d_inode` and prints stored value.
- Integration/risk/study notes: depends on LSM BPF support and inode local storage helpers; sample never initializes a nonzero value, so printed data is only meaningful if storage was set elsewhere.

## `sources/bcc/examples/local_storage/task_storage.py`
- Purpose: demonstrates task local storage across kfunc entry/exit probes.
- Key symbols/config: `BPF_TASK_STORAGE(task_storage_map, __u64)`; `KFUNC_PROBE(inet_listen)` stores `bpf_ktime_get_ns()`, `KRETFUNC_PROBE(inet_listen)` retrieves/deletes it and prints latency.
- Integration/risk/study notes: requires kernels with BTF-enabled kfunc/kretfunc hooks; state lifetime is tied to the current task object, not a socket.

## `sources/bcc/examples/lua/CMakeLists.txt`
- Purpose: installs Lua examples and their companion C source files.
- Key symbols/config: `file(GLOB C_FILES *.c)` and `file(GLOB LUA_FILES *.lua)`; C files are installed as data, Lua files as executables.
- Integration/risk/study notes: packaging-only; globbing means newly added files are auto-included.

## `sources/bcc/examples/lua/bashreadline.c`
- Purpose: BPF-side uretprobe body for capturing strings returned by bash `readline()`.
- Key symbols/config: `struct str_t { u64 pid; char str[80]; }`, `BPF_PERF_OUTPUT(events)`, and `printret()` reading `PT_REGS_RC(ctx)` with `bpf_probe_read_user`.
- Integration/risk/study notes: assumes return register carries a valid user pointer and truncates commands to 79 bytes plus NUL.

## `sources/bcc/examples/lua/bashreadline.lua`
- Purpose: Lua front-end for the bash-readline perf-buffer example.
- Key symbols/config: loads `bashreadline.c`, attaches a return uprobe on `/bin/bash:readline`, decodes perf events with an explicit struct signature, and prints `TIME PID COMMAND`.
- Integration/risk/study notes: depends on `bcc-lua`, LuaJIT `ffi`, and the neighboring C source; integration is clean because the C and Lua sides share the same struct layout manually.

## `sources/bcc/examples/lua/kprobe-latency.lua`
- Purpose: pure-Lua BPF example measuring block I/O latency and rendering a text histogram.
- Key symbols/config: shared hash `map` stores start times keyed by request pointer; `lat_map` array holds histogram bins; probes `blk_start_request` and `blk_account_io_done`.
- Integration/risk/study notes: uses the Lua BPF DSL rather than embedded C; histogram scale is approximate (`3 * log2(delta)`), and request-pointer reuse or missing start events can skew counts.

## `sources/bcc/examples/lua/kprobe-write.lua`
- Purpose: minimal Lua kprobe example counting hits on `sys_write`.
- Key symbols/config: one-element array map, `bpf.kprobe('myprobe:sys_write', ...)`, atomic `xadd(map[0], 1)`, user loop prints 10 samples.
- Integration/risk/study notes: simple sanity-check sample; syscall symbol naming may differ by kernel/arch.

## `sources/bcc/examples/lua/memleak.lua`
- Purpose: Lua port of a malloc/kmalloc leak detector that tracks outstanding allocations and aggregates by stack trace.
- Key symbols/config: BPF text template with `sizes`, `allocs`, `stack_traces`; CLI options inject `SIZE_FILTER`, `STACK_FLAGS`, `SHOULD_PRINT`, and `SAMPLE_EVERY_N`; supports user-space `malloc/free` or kernel `__kmalloc/kfree`.
- Integration/risk/study notes: depends on Lua helper modules (`argparse`, `posix`, `table.values`) and symbol cache resolution; example notes a TODO around kernel `__kmalloc` return probe attachment, so kernel mode is less polished.

## `sources/bcc/examples/lua/offcputime.lua`
- Purpose: summarizes off-CPU time per stack trace using a finish-task-switch kprobe.
- Key symbols/config: BPF maps `counts`, `start`, `stack_traces`; `FILTER` is string-substituted from CLI args (`pid` or `user-only`); user space resolves kernel symbols and optionally prints folded-ish output.
- Integration/risk/study notes: sample only uses kernel stacks in current code; off-CPU accounting depends on scheduler hook fidelity and can miss events if `start` bookkeeping is filtered or evicted.

## `sources/bcc/examples/lua/sock-parse-dns.lua`
- Purpose: Lua socket-filter example parsing DNS/UDP packets and counting low-byte QTYPE frequency.
- Key symbols/config: array map of 256 counters; loopback socket filter accesses packet dissectors (`pkt.ip`, `ip.udp`), manually skips up to two QNAME labels, then increments `map[qtype]`.
- Integration/risk/study notes: parser is intentionally partial and assumes a very small QNAME shape; deeper labels or compressed names are not handled.

## `sources/bcc/examples/lua/sock-parse-http.lua`
- Purpose: socket-filter example counting common HTTP methods/responses on loopback TCP traffic.
- Key symbols/config: hash map keyed by 4-byte method prefix; filter requires ingress loopback traffic, checks first 4 bytes for `HTTP/GET /POST/PUT /HEAD/DELE`, then increments hash entries.
- Integration/risk/study notes: only matches fixed prefixes and short payload availability; method decoding uses raw 32-bit network-order keys converted with `bpf.ntoh`.

## `sources/bcc/examples/lua/sock-proto.lua`
- Purpose: counts loopback packets per IP protocol.
- Key symbols/config: hash map preseeded for ICMP/TCP/UDP, socket program reads `pkt.ip.proto`, user loop prints counts for protocols 1/6/17.
- Integration/risk/study notes: trivial classifier example; only sees traffic on `lo`.

## `sources/bcc/examples/lua/sock-protolen.lua`
- Purpose: sums packet bytes per IP protocol instead of packet counts.
- Key symbols/config: typed array map (`uint32_t` -> `uint64_t`), socket program does `xadd(map[proto], skb.len)`.
- Integration/risk/study notes: array avoids key allocation overhead; still loopback-only.

## `sources/bcc/examples/lua/strlen_count.lua`
- Purpose: traces `strlen()` arguments for a given PID using a C uprobe embedded via Lua.
- Key symbols/config: `PID` placeholder is string-substituted into C source; probe reads `PT_REGS_PARM1(ctx)` into a 128-byte stack buffer and prints via trace pipe.
- Integration/risk/study notes: PID filtering happens in BPF; fixed buffer truncates long strings and assumes readable user memory.

## `sources/bcc/examples/lua/task_switch.lua`
- Purpose: counts task-switch pairs (`prev_pid -> curr_pid`) using `finish_task_switch`.
- Key symbols/config: `struct key_t { u32 prev_pid; u32 curr_pid; }`, `BPF_HASH(stats, ..., 1024)`, `lookup_or_try_init`.
- Integration/risk/study notes: interactive sample pauses on `io.read()` then dumps map contents; useful for demonstrating keyed counters, not a scalable long-run profiler.

## `sources/bcc/examples/lua/tracepoint-offcputime.lua`
- Purpose: off-CPU summarizer using a sched tracepoint instead of kprobe.
- Key symbols/config: `starts`, `counts`, and `stack_traces` maps; tracepoint handler updates sleep start for `prev_pid`, computes delta for `next_pid`, captures a stack ID, and aggregates microseconds.
- Integration/risk/study notes: symbolization is done by eagerly parsing `/proc/kallsyms`; map sizes are tiny (“made smaller to fit default memory limits”), so collisions/eviction are likely in busy workloads.

## `sources/bcc/examples/lua/uprobe-readline-perf.lua`
- Purpose: Lua uretprobe example that emits bash `readline()` results through a perf-event array.
- Key symbols/config: `sample_t` struct, `events = bpf.map('perf_event_array')`, uprobe copies `ptregs.ax` into the sample and calls `perf_submit`.
- Integration/risk/study notes: x86-register-specific (`ax`) and return-probe-specific; unlike trace_pipe variants, this uses structured binary events.

## `sources/bcc/examples/lua/uprobe-readline.lua`
- Purpose: simpler readline tracer that prints to trace pipe directly.
- Key symbols/config: uprobe copies `ptregs.ax` into a 40-byte buffer and `print()`s from BPF DSL; user space reads `bpf.tracelog()`.
- Integration/risk/study notes: short fixed buffer and architecture-specific register usage make it a teaching example only.

## `sources/bcc/examples/lua/uprobe-tailkt.lua`
- Purpose: traces Kyoto Tycoon key operations by attaching to a specific C++ mangled symbol with key filtering.
- Key symbols/config: CLI accepts `get|set|any` and optional key pattern; probe inspects `parm2/parm3/parm5` to read key buffer, key length, and writable flag.
- Integration/risk/study notes: ABI assumptions are spelled out in comments; coupling to one exact function signature and path (`/usr/local/bin/ktserver`) makes this fragile across builds.

## `sources/bcc/examples/lua/usdt_ruby.lua`
- Purpose: demonstrates USDT tracing from Ruby’s `method__entry` probe.
- Key symbols/config: BPF program uses `bpf_usdt_readarg(2, ...)` to fetch function-name pointer; Lua front-end enables the probe for a given PID and traces via pipe.
- Integration/risk/study notes: requires a Ruby runtime exposing the expected USDT probe shape; usage string says `rubysyms.lua`, which looks stale relative to filename.

## `sources/bcc/examples/networking/CMakeLists.txt`
- Purpose: top-level installer for networking examples and subdirectories.
- Key symbols/config: installs three data files and four executable scripts, then adds subdirs for distributed bridge, neighbor sharing, vlan learning, tunnel monitor, http_filter, and xdp.
- Integration/risk/study notes: build packaging only; notable that some visible directories like `dns_matching`, `tcp_mon_block`, and `vlan_filter` are not added here.

## `sources/bcc/examples/networking/distributed_bridge/CMakeLists.txt`
- Purpose: installs distributed-bridge example assets and scripts.
- Key symbols/config: data files are `simulation.py`, `tunnel.c`, `tunnel_mesh.c`; executable scripts are `main.py`, `tunnel_mesh.py`, `tunnel.py`.
- Integration/risk/study notes: packaging only.

## `sources/bcc/examples/networking/distributed_bridge/main.py`
- Purpose: builds a multi-namespace VXLAN/GRETAP bridge simulation and launches per-host tunnel agents.
- Key symbols/config: global flags `multicast`, `dhcp`, `gretap` are derived from argv keywords; `TunnelSimulation.start()` creates namespaces, starts `tunnel.py` or `tunnel_mesh.py`, and validates connectivity with ping.
- Integration/risk/study notes: depends on `pyroute2`, local helper `simulation.py`, and privileged namespace/network operations; exception handling is broad, and lifecycle cleanup relies on best-effort process termination.

## `sources/bcc/examples/networking/distributed_bridge/simulation.py`
- Purpose: reusable helper for creating namespaces, veth pairs, optional BPF tc hooks, and subprocesses.
- Key symbols/config: `_ns_add_ifc()` is the core utility; it can create/move interfaces, set IPv4/MAC, optionally disable IPv6, attach ingress tc BPF, and launch namespace-local commands.
- Integration/risk/study notes: repeated in several networking example directories; operationally useful, but heavy use of `except:` and pyroute2 commit workarounds show this is pragmatic test harness code rather than hardened library code.

## `sources/bcc/examples/networking/distributed_bridge/tunnel.c`
- Purpose: tc classifier pair implementing multicast VXLAN bridge learning and forwarding.
- Key symbols/config: `vni2if`, `mac2host`, and singleton `conf` maps; `handle_ingress()` learns `(src MAC, tenant ifindex) -> host` from tunnel metadata, `handle_egress()` looks up destination MAC and sets tunnel key before redirecting to the encapsulation interface.
- Integration/risk/study notes: relies on `bcc/proto.h` parsing helpers and tc clone-redirect semantics; broadcast fallback is represented by MAC `0xFFFFFFFFFFFF`, so unknown-unicast behavior is simplistic.

## `sources/bcc/examples/networking/distributed_bridge/tunnel.py`
- Purpose: user-space controller for the multicast VXLAN bridge mode.
- Key symbols/config: loads `tunnel.c`, attaches `handle_ingress` to VXLAN ingress and `handle_egress` to per-tenant dummy interfaces, seeds `conf`, `vni2if`, and broadcast `mac2host` entries, and creates per-VNI bridges with IPs.
- Integration/risk/study notes: depends on `pyroute2`, `netaddr`, and privileged network setup; statistics dump at exit reads `mac2host` as learned control-plane state.

## `sources/bcc/examples/networking/distributed_bridge/tunnel_mesh.c`
- Purpose: tc classifiers for mesh mode, where forwarding keys include both VNI and remote IPv4.
- Key symbols/config: `tunkey2if`, `if2tunkey`, and `conf`; ingress maps tunnel metadata to a local interface and marks `skb->tc_index = 1`, while egress avoids looping externally sourced packets back into the tunnel.
- Integration/risk/study notes: simpler than multicast mode because no MAC learning is done in BPF; loop suppression hinges entirely on `tc_index`.

## `sources/bcc/examples/networking/distributed_bridge/tunnel_mesh.py`
- Purpose: controller for mesh VXLAN/GRETAP mode, optionally with DHCP-based bridge addressing.
- Key symbols/config: parses `num_hosts`, `host_id`, `dhcp`, `gretap`; populates `tunkey2if`/`if2tunkey` for each remote host and VNI; optionally spawns `dnsmasq` and `dhclient`.
- Integration/risk/study notes: operationally dense and very side-effectful; DHCP address acquisition uses a busy retry loop reading `ip addr show`, and process/file cleanup is best effort.

## `sources/bcc/examples/networking/dns_matching/dns_matching.c`
- Purpose: socket filter that passes only DNS request packets whose queried name matches a BPF hash-map entry.
- Key symbols/config: `cache` map keyed by a 255-byte raw DNS-name encoding; parser walks Ethernet/IP/UDP/DNS headers, rejects responses, copies QNAME bytes into `Key`, and returns `-1` only on match.
- Integration/risk/study notes: parser ignores IP header options despite computing `hlen_bytes` and does not handle DNS compression; returning `0` drops all non-matching traffic by design.

## `sources/bcc/examples/networking/dns_matching/dns_matching.py`
- Purpose: front-end that loads the DNS filter, encodes domain names into DNS wire format, seeds the BPF map, and prints matched packets after parsing them in user space.
- Key symbols/config: `encode_dns()`, `add_cache_entry()`, argparse for `--interface` and `--domains`, raw-socket attach, `dnslib.DNSRecord.parse(payload)` for display.
- Integration/risk/study notes: map encoding is the crucial ABI bridge to `dns_matching.c`; blocking `os.read()` and raw packet parsing assume root privileges and Ethernet/IPv4/UDP framing.

## `sources/bcc/examples/networking/http_filter/CMakeLists.txt`
- Purpose: installs the HTTP socket-filter examples and README.
- Key symbols/config: packages both “simple” and “complete” C/Python pairs.
- Integration/risk/study notes: packaging only.

## `sources/bcc/examples/networking/http_filter/http-parse-complete.c`
- Purpose: socket filter that keeps initial HTTP request packets and all subsequent packets belonging to the same TCP 4-tuple session.
- Key symbols/config: `sessions` hash keyed by `{src_ip,dst_ip,src_port,dst_port}` with `Leaf.timestamp`; parser computes IP/TCP header lengths safely, tests payload prefixes for HTTP verbs/status, and uses the map to keep continuation packets.
- Integration/risk/study notes: BPF-side session state exists solely to help user-space URL reassembly; timestamps are initialized to zero and later aged in Python, so cleanup correctness depends on user-space cooperation.

## `sources/bcc/examples/networking/http_filter/http-parse-complete.py`
- Purpose: user-space reassembler/printer for URLs from the “complete” HTTP filter.
- Key symbols/config: parses interface args, attaches the socket filter, maintains `local_dictionary` for partially seen request lines, and periodically ages the `sessions` BPF map via `cleanup()`.
- Integration/risk/study notes: tightly paired with the session-tracking BPF map; parsing is IPv4/TCP/Ethernet specific and manual, with broad `except:` blocks around map deletion.

## `sources/bcc/examples/networking/http_filter/http-parse-simple.c`
- Purpose: minimal socket filter that keeps only packets whose TCP payload begins with common HTTP verbs or `HTTP`.
- Key symbols/config: safe dynamic IP-header advance, payload-length check, manual 7-byte prefix load via `load_byte`, and simple `KEEP`/`DROP` returns.
- Integration/risk/study notes: stateless and much easier to reason about than the “complete” version, but it misses split request lines and any HTTP traffic not starting at packet payload offset zero.

## `sources/bcc/examples/networking/http_filter/http-parse-simple.py`
- Purpose: user-space printer for first request/status lines from packets returned by the simple HTTP filter.
- Key symbols/config: manual argv parsing, raw socket attach, user-space extraction of IP/TCP header lengths, and byte-by-byte print until `\r\n`.
- Integration/risk/study notes: no session reassembly; this only works when the request line fits in one packet and arrives unfragmented.

## `sources/bcc/examples/networking/neighbor_sharing/CMakeLists.txt`
- Purpose: installs the neighbor-sharing example.
- Key symbols/config: packages README, shared `simulation.py`, `tc_neighbor_sharing.c`, and executable `tc_neighbor_sharing.py`.
- Integration/risk/study notes: packaging only.

## `sources/bcc/examples/networking/neighbor_sharing/simulation.py`
- Purpose: same namespace/veth/BPF simulation helper pattern used elsewhere.
- Key symbols/config: identical lifecycle and `_ns_add_ifc()` behavior to the distributed-bridge version.
- Integration/risk/study notes: duplicated support code; study once, then compare only directory-specific consumers.

## `sources/bcc/examples/networking/neighbor_sharing/tc_neighbor_sharing.c`
- Purpose: tc-based demo of sharing learned client IP state between interfaces to classify “known neighbor” traffic.
- Key symbols/config: `learned_ips` hash keyed by destination/source IPv4; `classify_neighbor()` learns source IPs, `classify_wan()` checks whether destination IP exists and returns stored class value, `pass()` is a trivial allow function.
- Integration/risk/study notes: very small policy model; only IPv4 is handled and any non-IP or unknown-IP traffic falls through to class `0`.

## `sources/bcc/examples/networking/neighbor_sharing/tc_neighbor_sharing.py`
- Purpose: builds a namespace simulation with “neighbors”, “locals”, and a WAN interface to demonstrate tc-based rate limiting based on learned IP membership.
- Key symbols/config: loads three tc functions (`classify_wan`, `pass`, `classify_neighbor`), attaches two ingress filters with different priorities/rates to WAN, and spawns `netserver` in namespaces.
- Integration/risk/study notes: integration role is mostly orchestration of the BPF classifier into qdisc policy; behavior depends on pyroute2 tc syntax and privileged setup.

## `sources/bcc/examples/networking/net_monitor.py`
- Purpose: socket-filter example that aggregates packet counts by `(src_ip,dst_ip)` and prints them once per second.
- Key symbols/config: embedded C uses `packet_cnt` hash keyed by a packed `u64` of source/destination IPv4 addresses; accepts TCP/UDP/ICMP only and returns `-1` so packets are delivered to the raw socket.
- Integration/risk/study notes: user-space clears the map after each interval to report deltas; key packing is simple but endian-sensitive if reused elsewhere.

## `sources/bcc/examples/networking/simple_tc.py`
- Purpose: smoke test for tc `SCHED_CLS` attachment via BCC and pyroute2.
- Key symbols/config: one-function BPF program always returns `1`; script creates a temporary veth pair, attaches the function to both ingress and egress-style qdiscs, then deletes the link.
- Integration/risk/study notes: primarily validates environment/tooling, not packet logic.

## `sources/bcc/examples/networking/simulation.py`
- Purpose: shared namespace/veth/BPF simulation helper at the top networking example level.
- Key symbols/config: same structure and methods as the directory-local copies.
- Integration/risk/study notes: repeated code across directories suggests examples were kept self-contained rather than centralized.

## `sources/bcc/examples/networking/sockmap.py`
- Purpose: demonstrates `BPF_SOCKHASH`, `SOCK_OPS`, and `SK_MSG` hooks to redirect loopback IPv4 traffic between sockets within a cgroup.
- Key symbols/config: `sock_key` identifies 5-tuple-ish socket endpoints; `bpf_sockhash()` populates `sock_hash` on established connections; `bpf_redir()` builds reverse lookup key and calls `msg_redirect_hash(..., BPF_F_INGRESS)`.
- Integration/risk/study notes: depends on cgroup v2 attachment, `BPFAttachType`, and direct map FD attachment; script has a visible bug at the end using `sleep(1)` without importing `sleep`.

## `sources/bcc/examples/networking/tc_perf_event.py`
- Purpose: tc example showing `perf_submit_skb()` to export packet payload plus metadata to user space.
- Key symbols/config: embedded program filters IPv6 ICMPv6 on egress and writes a magic value plus skb bytes to `skb_events`; Python callback reconstructs a struct with trailing raw packet data and prints echo requests.
- Integration/risk/study notes: assumes fixed offsets into the emitted raw packet for IPv6 headers and ICMP type; this is an ABI teaching example for perf-buffer packet export.

## `sources/bcc/examples/networking/tcp_mon_block/src/allow_list.json`
- Purpose: sample configuration mapping monitored PIDs to allowed outbound IPs/URLs.
- Key symbols/config: each object has a string `pid` and `allow_list` array; URLs are later resolved to IPv4 addresses in Python.
- Integration/risk/study notes: user-space only; hostname resolution time and DNS answers become part of effective policy.

## `sources/bcc/examples/networking/tcp_mon_block/src/http_client.py`
- Purpose: simple test client that exercises allowed and blocked SSRF-style outbound requests through the monitored web server.
- Key symbols/config: first request uses allowed `https://api.ipify.org`, second uses a disallowed MAC-vendor API URL.
- Integration/risk/study notes: depends on the paired Flask server and the policy loader; behavior is demonstrative rather than robust.

## `sources/bcc/examples/networking/tcp_mon_block/src/tcp_mon_block.c`
- Purpose: mixed kprobe/tracepoint/tc eBPF program that records forbidden outbound TCP connections from selected PIDs and drops matching packets at egress.
- Key symbols/config: maps `monitored_connections`, `allow_list`, `pid_list`, perf outputs `blocked_events` and `verbose_events`; `trace_connect_entry()` populates blocked connection keys at `tcp_connect`, `handle_egress()` drops matching packets, and `TRACEPOINT_PROBE(sock, inet_sock_set_state)` cleans up on close.
- Integration/risk/study notes: good example of multi-hook policy composition; policy is IPv4-only, `allow_list` is global by destination IP rather than per-PID, and static `VERBOSE_OUTPUT` is toggled by Python source rewriting rather than a runtime knob.

## `sources/bcc/examples/networking/tcp_mon_block/src/tcp_mon_block.py`
- Purpose: control plane for the in-process firewall example: loads config, resolves allowed hosts, attaches kprobe/tc programs, and prints blocked/verbose events.
- Key symbols/config: `parse_address()` normalizes URL/IP entries, `create_bpf_allow_list()` populates `allow_list` and `pid_list`, `create_tc()` ensures `clsact`, and verbose mode source-rewrites the BPF text.
- Integration/risk/study notes: tightly couples JSON config to BPF maps; visible issue: literal `#define` lines appear in Python source near TC parent comments, which is invalid Python syntax as shown.

## `sources/bcc/examples/networking/tcp_mon_block/src/web_server.py`
- Purpose: intentionally vulnerable Flask server used to demonstrate blocking outbound SSRF requests.
- Key symbols/config: `/public_ip` endpoint reads `api` query parameter and proxies it with `requests.get()`, with IPv6 disabled in urllib3.
- Integration/risk/study notes: integration target for `tcp_mon_block`; security flaw is intentional and central to the example.

## `sources/bcc/examples/networking/tunnel_monitor/CMakeLists.txt`
- Purpose: installs tunnel-monitor example assets, scripts, and images.
- Key symbols/config: packages `monitor.c`, `simulation.py`, `main.py`, `monitor.py`, setup/traffic scripts, and UI assets.
- Integration/risk/study notes: packaging only.

## `sources/bcc/examples/networking/tunnel_monitor/main.py`
- Purpose: builds a multi-host VXLAN simulation, launches netservers and one monitor instance, and serves a browser UI directory over HTTP.
- Key symbols/config: `num_hosts = 9`, `num_vnis = 4`; hosts get VXLAN devices and bridges with per-VNI client veths; `serve_http()` serves `chord-transitions` on port 8080.
- Integration/risk/study notes: ties the BPF monitor to a specific visualization directory layout; root/network privileges and local UI checkout are assumed.

## `sources/bcc/examples/networking/tunnel_monitor/monitor.c`
- Purpose: tc-based tunnel traffic monitor that records per-VNI/per-endpoint counters for inner and outer IPv4 flows.
- Key symbols/config: `stats` hash keyed by `{inner_sip,inner_dip,outer_sip,outer_dip,vni}`, `parser` prog array for staged parsing, `skb->cb[]` scratch slots to pass outer metadata to inner parser.
- Integration/risk/study notes: good example of tc tail-call style decomposition; only VXLAN over UDP/IPv4 is parsed, multicast/broadcast outer destination MACs are skipped, and `skb->cb` scratch use assumes exclusive control of those slots.

## `sources/bcc/examples/networking/tunnel_monitor/monitor.py`
- Purpose: attaches the monitor tc programs, configures the prog-array jump table, and periodically writes total/delta JSON snapshots for the web UI.
- Key symbols/config: loads four tc funcs (`handle_ingress`, `handle_egress`, `handle_outer`, `handle_inner`), fills `parser[1]` and `parser[2]`, and serializes map entries into `tunnel.json` and `tunnel-delta.json`.
- Integration/risk/study notes: integration role is pure control-plane/exporter; JSON files are atomically rotated via rename, but the infinite loop leaves `ipdb.release()` unreachable.

## `sources/bcc/examples/networking/tunnel_monitor/setup.sh`
- Purpose: fetches and prepares the `chord-transitions` visualization dependency.
- Key symbols/config: clones GitHub repo if missing, prepends local `node_modules/.bin`, installs `bower` via `npm` if absent, then runs `bower install` with `--allow-root` when needed.
- Integration/risk/study notes: setup is environment-specific and relies on now-dated frontend tooling (`bower`).

## `sources/bcc/examples/networking/tunnel_monitor/simulation.py`
- Purpose: same reusable namespace/veth/BPF simulation helper pattern.
- Key symbols/config: identical to other `simulation.py` copies.
- Integration/risk/study notes: duplicated harness code.

## `sources/bcc/examples/networking/tunnel_monitor/traffic.sh`
- Purpose: convenience script to generate tunnel traffic from `host0` using multiple tmux/byobu panes and varying ping sizes/destinations.
- Key symbols/config: chooses `sudo ip netns exec host0` when not root, creates a `tunnel1` tmux session if absent, then launches many `ping` commands.
- Integration/risk/study notes: strongly coupled to namespace names from `main.py`; repeated window names (`c3`, `c5`) are cosmetic but make session layout less clear.

## `sources/bcc/examples/networking/vlan_filter/data-plane-tracing.c`
- Purpose: socket filter that keeps only UDP packets destined to port 4789, i.e. VXLAN data-plane traffic.
- Key symbols/config: Ethernet -> IPv4 -> UDP parser using `bcc/proto.h`; returns `-1` on VXLAN UDP packets and `0` otherwise.
- Integration/risk/study notes: the name mentions VLAN tracing, but the kernel filter itself only isolates VXLAN traffic; richer decoding happens in Python.

## `sources/bcc/examples/networking/vlan_filter/data-plane-tracing.py`
- Purpose: user-space parser/exporter for VXLAN packets, printing or Kafka-sending host/VNI/VLAN/inner-flow metadata.
- Key symbols/config: manual argv parsing for interface/Kafka target; raw offsets decode outer IPs, UDP ports, VNI, inner MACs, VLAN ID, inner IPs/ports; if `-k` is set it publishes CSV-like records to Kafka.
- Integration/risk/study notes: very offset-dependent and fragile; several field extractions look suspect (`VNI` and `VLANID` add bytes instead of assembling bitfields, `src_vm_port` duplicates byte 88), so this is best studied as an example of packet scraping, not trusted decoding.

## `sources/bcc/examples/networking/vlan_filter/test_setup.sh`
- Purpose: elaborate shell harness to build namespaces, VLAN-aware bridges, VXLAN links, and veth topology for the VLAN/VXLAN tracing example.
- Key symbols/config: creates six namespaces, multiple bridges (`brx`, `bry`, `brvx`, `brvy`, `brjx`, `brjy`), VLAN filtering rules, and VXLAN ID 10.
- Integration/risk/study notes: operational scaffolding only; assumes root and several legacy tools (`ifconfig`, `brctl`).

## `sources/bcc/examples/networking/vlan_filter/test_traffic.sh`
- Purpose: minimal traffic generator for the VLAN/VXLAN test topology.
- Key symbols/config: two `ping` commands across the configured VLAN-separated networks.
- Integration/risk/study notes: assumes `test_setup.sh` has already run successfully.

## `sources/bcc/examples/networking/vlan_learning/CMakeLists.txt`
- Purpose: installs the VLAN learning example.
- Key symbols/config: packages README, shared simulation helper, kernel program, and Python controller.
- Integration/risk/study notes: packaging only.

## `sources/bcc/examples/networking/vlan_learning/simulation.py`
- Purpose: repeated namespace/veth/BPF simulation utility.
- Key symbols/config: same helper API as sibling directories.
- Integration/risk/study notes: duplicated harness code.

## `sources/bcc/examples/networking/vlan_learning/vlan_learning.c`
- Purpose: tc example that learns reverse VLAN/interface mappings dynamically and forwards between a physical VLAN trunk and virtual endpoints.
- Key symbols/config: `ingress` maps source MAC to output ifindex/config, `egress` maps source ifindex to learned reverse path and VLAN tags; `handle_phys2virt()` pops VLAN and redirects inward, `handle_virt2phys()` pushes saved VLAN tags and redirects outward.
- Integration/risk/study notes: clever demonstration of BPF-assisted L2/VLAN learning; reverse learning is keyed only by ifindex, so multi-tenant ambiguity would appear if interfaces are reused more broadly.

## `sources/bcc/examples/networking/vlan_learning/vlan_learning.py`
- Purpose: builds a simulated physical trunk plus worker/client namespaces and drives the VLAN-learning datapath.
- Key symbols/config: seeds `ingress` map with worker MAC -> ifindex ownership, attaches `handle_phys2virt` to `eth0b` ingress and `handle_virt2phys` to worker namespaces, then launches curl loops and prints ingress/egress byte counters.
- Integration/risk/study notes: integration role is controller/demo harness; uses randomized VLAN assignment and duplicated client IPs (`172.16.1.100/24`) in separate namespaces.

## `sources/bcc/examples/networking/xdp/CMakeLists.txt`
- Purpose: installs all Python XDP examples in the directory.
- Key symbols/config: `file(GLOB PY_FILES *.py)` and `install(PROGRAMS ...)`.
- Integration/risk/study notes: packaging only.

## `sources/bcc/examples/networking/xdp/xdp_drop_count.py`
- Purpose: XDP/tc example dropping packets and counting them by L3 protocol.
- Key symbols/config: CLI chooses skb/driver/hardware mode; embedded C uses configurable `MAPTYPE`, `CTXTYPE`, and `RETURNCODE`; parser handles up to two VLAN headers and counts IPv4/IPv6 next-protocol IDs in `dropcnt`.
- Integration/risk/study notes: demonstrates compile-time specialization and XDP attach modes; hardware-offload mode switches to a non-percpu array and requires passing `device` into `BPF(...)`.

## `sources/bcc/examples/networking/xdp/xdp_macswap_count.py`
- Purpose: XDP example that counts packets by L3 protocol and reflects UDP traffic back out by swapping MAC addresses and returning `XDP_TX`.
- Key symbols/config: `swap_src_dst_mac()`, `BPF_PERCPU_ARRAY(dropcnt, long, 256)`, one- or two-VLAN parser, protocol-specific branch for `IPPROTO_UDP`.
- Integration/risk/study notes: demonstrates in-place frame mutation; only L2 headers are rewritten, so practical use is limited to controlled networks.

## `sources/bcc/examples/networking/xdp/xdp_redirect_cpu.py`
- Purpose: redirects incoming packets to a selected CPU via `BPF_CPUMAP`.
- Key symbols/config: `cpumap`, one-element `dest` array for chosen CPU, `rxcnt` percpu counter; user space validates CPU ID and seeds queue size `192` in the cpumap entry.
- Integration/risk/study notes: educational example of cpumap redirect; only Ethernet length is checked, with no protocol parsing.

## `sources/bcc/examples/networking/xdp/xdp_redirect_map.py`
- Purpose: redirects packets from one interface to another using `BPF_DEVMAP`.
- Key symbols/config: `tx_port` devmap with slot 0 set to output ifindex, `rxcnt` counter, and `swap_src_dst_mac()` before `redirect_map(0, 0)`.
- Integration/risk/study notes: attaches a dummy XDP program to the egress interface too; like the MAC-swap example, only L2 is rewritten.

## `sources/bcc/examples/perf/ipc.py`
- Purpose: measures per-call instructions-per-cycle around a traced user-space function using perf hardware counters plus uprobes.
- Key symbols/config: BPF perf arrays `clk` and `inst`, perf-output `output`, percpu array `data`; `trace_start()` snapshots cycles/instructions/time and `trace_end()` submits deltas; Python opens perf events for `CPU_CYCLES` and `INSTRUCTIONS`.
- Integration/risk/study notes: comments correctly call out multiplexing and relocation caveats; per-CPU storage means accuracy assumes entry/exit occur on the same CPU or at least read the same per-CPU slots.

## `sources/bcc/examples/ringbuf/ringbuf_output.py`
- Purpose: demonstrates `BPF_RINGBUF_OUTPUT` with direct `ringbuf_output()` from a tracepoint.
- Key symbols/config: tracepoint `syscalls:sys_enter_openat`, `struct event` with filename/dfd/flags/mode, Python `open_ring_buffer(callback)` and formatted printing.
- Integration/risk/study notes: compact example contrasting ring buffer APIs with perf buffers; filename is truncated to 16 bytes.

## `sources/bcc/examples/ringbuf/ringbuf_submit.py`
- Purpose: demonstrates reserve/submit style ring-buffer usage.
- Key symbols/config: `buffer.ringbuf_reserve(sizeof(struct event))`, fill-in-place, `ringbuf_submit(event, 0)`; Python consumes with `ring_buffer_consume()`.
- Integration/risk/study notes: same event source as the previous example but with a larger 64-byte filename and explicit allocation failure handling.

## `sources/bcc/examples/tracing/CMakeLists.txt`
- Purpose: installs tracing examples, including Python scripts, embedded C snippets, and text docs.
- Key symbols/config: globs `*.c`, `*.py`, and `*.txt` separately.
- Integration/risk/study notes: packaging only.

## `sources/bcc/examples/tracing/biolatpcts.py`
- Purpose: block I/O latency percentile example using three nested percpu bucket arrays with progressively finer granularity.
- Key symbols/config: raw tracepoint `block_rq_complete`, arrays `lat_100ms`, `lat_1ms`, `lat_10us`, and Python `calc_lat_pct()` that reconstructs p50/p75/p90/p99 from interval deltas.
- Integration/risk/study notes: useful study piece for multi-resolution histograms; relies on `rq->io_start_time_ns` availability and ignores request classification.

## `sources/bcc/examples/tracing/bitehist.py`
- Purpose: prints both log2 and linear histograms of completed block I/O sizes.
- Key symbols/config: two `BPF_HISTOGRAM` maps, `trace_req_done()` increments on `req->__data_len / 1024`, and Python picks one of several kernel completion probes depending on kernel version.
- Integration/risk/study notes: good example of runtime probe fallback for kernel compatibility.

## `sources/bcc/examples/tracing/dddos.py`
- Purpose: rudimentary DDoS detector based on unusually small inter-arrival times of packets entering `ip_rcv`.
- Key symbols/config: `rcv_packets` hash stores last packet count/timestamp in slots 0 and 1; when more than `MAX_NB_PACKETS` consecutive packets arrive within `LEGAL_DIFF_TIMESTAMP_PACKETS` ns, a perf event is emitted.
- Integration/risk/study notes: deliberately simplistic heuristic with high false-positive risk; good study note for stateful timing in BPF, not for production IDS design.

## `sources/bcc/examples/tracing/disksnoop.py`
- Purpose: basic disk I/O latency tracer printing operation type, size, and latency.
- Key symbols/config: `start` hash keyed by `struct request *`; entry probes on request start, completion probes on request done; user space decodes `cmd_flags` to `W/M/R`.
- Integration/risk/study notes: classic BCC example; kernel fallback logic mirrors `bitehist.py`.

## `sources/bcc/examples/tracing/hello_fields.py`
- Purpose: “Hello World” kprobe example using `trace_fields()` formatting.
- Key symbols/config: inline BPF function writes `Hello, World!` to trace pipe; Python attaches to syscall `clone`.
- Integration/risk/study notes: simplest trace-pipe consumer pattern.

## `sources/bcc/examples/tracing/hello_perf_output.py`
- Purpose: “Hello World” rewritten to use `BPF_PERF_OUTPUT` instead of trace pipe.
- Key symbols/config: `struct data_t { pid, ts, comm }`, `events.perf_submit()`, Python callback converts monotonic ns timestamps into relative seconds.
- Integration/risk/study notes: standard starter example for structured perf events.

## `sources/bcc/examples/tracing/hello_perf_output_using_ns.py`
- Purpose: variant of the perf-output hello example that reports PID namespace-local PIDs using `bpf_get_ns_current_pid_tgid()`.
- Key symbols/config: substitutes current PID namespace `DEV` and `INO` values into BPF text at load time, reads into `struct bpf_pidns_info`, then emits `ns.pid`.
- Integration/risk/study notes: good study example of namespace-aware helper usage; depends on kernel support for that helper.

## `sources/bcc/examples/tracing/kvm_hypercall.py`
- Purpose: correlates KVM exit/entry tracepoints with `kvm_hypercall` when exit reason is `VMCALL` (`18`).
- Key symbols/config: single-byte `start` hash tracks whether a relevant `kvm_exit` was seen; subsequent `kvm_entry` and `kvm_hypercall` print context if flag remains set.
- Integration/risk/study notes: simple state machine across tracepoints; correlation is coarse because the map key is a constant rather than per-vCPU.

## `sources/bcc/examples/tracing/lbr.py`
- Purpose: advanced example using `bpf_get_branch_snapshot()` and a custom perf event to dump last-branch-record data when a syscall exit tracepoint or kretprobe fires.
- Key symbols/config: `branch_entry` percpu array buffer, generated conditions for return-value and PID filtering, perf branch sampling attr (`KERNEL|USER|COND`), and Python-side parser/pretty-printer with optional `addr2line`.
- Integration/risk/study notes: strong study value for dynamic BPF-text generation plus perf setup; output parsing depends on exact `bpf_trace_printk` tags, and `addr2line` resolution is optional but external.

## `sources/bcc/examples/tracing/mallocstacks.py`
- Purpose: aggregates allocated byte counts by user-space stack trace for `malloc()` in a target PID.
- Key symbols/config: `calls` hash keyed by stack ID, `stack_traces` map size configurable by second CLI arg, `alloc_enter()` records `size` against `get_stackid(..., BPF_F_USER_STACK)`.
- Integration/risk/study notes: post-processing sorts by bytes and symbolizes with `b.sym(..., show_offset=True)`; no free tracking, so this measures allocation volume, not live memory.

## `sources/bcc/examples/tracing/mysqld_query.py`
- Purpose: traces MySQL query strings through a USDT `query__start` probe.
- Key symbols/config: BPF program reads first USDT argument as query pointer, copies up to 128 bytes, and prints via trace pipe; Python enables the probe on the target PID using `USDT`.
- Integration/risk/study notes: depends on MySQL built with DTrace/USDT probe support; filename says `mysqld_query.py` but usage/help string mentions `mysqld_latency`, which looks stale.
