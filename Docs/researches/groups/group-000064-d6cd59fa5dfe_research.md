## `sources/bcc/examples/tracing/nflatency.py`
Purpose: Python front-end plus embedded eBPF for measuring `nf_hook_slow` latency and printing a log2 histogram keyed by netfilter protocol, hook, and coarse TCP state. `build_src()` injects hook/protocol filters and time unit scaling into `BPF_SRC`; `bucket_desc()` maps numeric keys to `NF_HOOKS`/`NF_PROTOS`/`TCP_FLAGS`.

Important symbols/configuration: kernel maps are `sts` (`BPF_PERCPU_ARRAY`) for entry/return correlation and `dist` (`BPF_HISTOGRAM`) for latency buckets; the eBPF side inspects `struct sk_buff`, `nf_hook_state`, and raw TCP/IP headers. CLI switches `--proto`, `--hook`, `--interval`, `--duration`, `--nano` directly alter generated C.

Dependencies/integration/risk/study notes: depends on BCC’s kprobe/kretprobe naming convention for `nf_hook_slow` and on unstable direct `sk_buff` header access (`head + network_header/transport_header`), which the comments explicitly flag as kernel-fragile. `ip_proto` is only assigned on IPv4/IPv6 paths, so other `skb->protocol` values leave it undefined before the TCP check.

## `sources/bcc/examples/tracing/nodejs_http_server.py`
Purpose: minimal Node.js USDT example tracing `http__server__request` and printing the request path from USDT arg 6. It demonstrates end-to-end `USDT(pid=...)`, `enable_probe(...)`, and `BPF(..., usdt_contexts=[u])`.

Important symbols/configuration: the eBPF program reads an address with `bpf_usdt_readarg(6, ...)`, copies a 128-byte user buffer with `bpf_probe_read_user`, then emits text via `bpf_trace_printk`. User space uses `trace_fields()` and `printb()` to consume the trace pipe.

Dependencies/integration/risk/study notes: tightly coupled to the probe ABI of the traced Node.js runtime; if arg ordering changes, output becomes wrong without verifier-visible failure. It uses `bpf_trace_printk`, so throughput and message size are limited, making this an example rather than a production transport.

## `sources/bcc/examples/tracing/setuid_monitor.py`
Purpose: tracepoint-based monitor for `syscalls:sys_enter_setuid` that emits PID/UID/timestamp/command through a perf buffer. It is a straightforward example of `TRACEPOINT_PROBE` plus `BPF_PERF_OUTPUT`.

Important symbols/configuration: `struct data_t` is the user/kernel ABI for events; `args->uid` comes from the tracepoint format contract mentioned in comments. `print_event()` decodes `b["events"].event(data)` and prints time in seconds from boot nanoseconds.

Dependencies/integration/risk/study notes: depends on the kernel tracepoint schema staying compatible with `args->uid`; unlike kprobes, that schema is relatively stable and self-describing under tracingfs. It does no filtering, so system-wide setuid activity can produce many events.

## `sources/bcc/examples/tracing/stack_buildid_example.py`
Purpose: sample perf-event profiler that records user stacks with build-ID-backed stack traces and prints resolved symbols after a short capture window. It showcases `BPF_STACK_TRACE_BUILDID` instead of plain address stacks.

Important symbols/configuration: `counts` hashes `(pid, user_stack_id, comm)` to sample counts; `stack_traces.get_stackid(&ctx->regs, BPF_F_USER_STACK)` captures user stacks on `PerfSWConfig.CPU_CLOCK`. `Get_libc_path()` and `b.add_module(...)` seed the symbol cache for offline resolution.

Dependencies/integration/risk/study notes: requires kernel support for build-ID stack traces and assumes relevant DSOs/binaries are manually added with `add_module()`, otherwise symbolization is partial. It samples only `cpu=0`, so results are not system-wide and skew toward whatever runs there.

## `sources/bcc/examples/tracing/stacksnoop.py`
Purpose: traces a named kernel function with a kprobe and prints the full kernel stack for each hit, optionally filtered by current PID and optionally showing symbol offsets. It is a stack-inspection demo, not an aggregator.

Important symbols/configuration: embedded C defines `BPF_STACK_TRACE(stack_traces, 128)` and submits `stack_id`, `pid`, `comm` through a perf buffer. The Python side injects a PID filter by string replacement, attaches to `args.function`, and resolves frames with `b.ksym(..., show_offset=offset)`.

Dependencies/integration/risk/study notes: integration depends on a resolvable kernel symbol and x86_64-oriented assumptions noted in the header. There is no guard for negative `stack_id`; if stack capture fails, `walk()` behavior depends on BCC/kernel handling.

## `sources/bcc/examples/tracing/strlen_count.py`
Purpose: counts observed `strlen()` input strings system-wide by attaching a uprobe to libc `strlen` entry and incrementing a hash keyed by the first 80 bytes of the user string. Output is a frequency table printed on Ctrl-C.

Important symbols/configuration: `struct key_t { char c[80]; }` is the aggregation key; `counts.lookup_or_try_init()` implements explicit increment logic. The uprobe attaches with `name="c", sym="strlen"`.

Dependencies/integration/risk/study notes: depends on libc symbol resolution through BCC’s `"c"` shorthand and only captures a prefix of long strings. Hash keys are raw buffers, so truncated or non-null-terminated inputs can coalesce unexpectedly.

## `sources/bcc/examples/tracing/strlen_hist.py`
Purpose: system-wide histogram of `strlen` return values using a uretprobe and a log2 histogram. It is the simplest distribution example in this set.

Important symbols/configuration: eBPF uses `PT_REGS_RC(ctx)` to read the function return and `dist.increment(bpf_log2l(...))`. User space prints once per second with `dist.print_log2_hist(sym + " return:")` and clears the map.

Dependencies/integration/risk/study notes: attaches to libc `strlen` by symbol name, so correctness depends on the symbol being directly probeable. The companion `strlen_hist_ifunc.py` exists because this variant breaks on IFUNC-based `strlen` implementations.

## `sources/bcc/examples/tracing/strlen_hist_ifunc.py`
Purpose: IFUNC-aware variant of the `strlen` histogram that first discovers the actual resolved implementation address, then attaches a uretprobe by offset. It handles libc builds where `strlen` is a GNU indirect function.

Important symbols/configuration: `get_indirect_function_sym()` calls `lib.bcc_resolve_symname()` with `use_symbol_type = STT_GNU_IFUNC`; `find_impl_func_offset()` temporarily installs entry/return probes to capture resolver IP and returned implementation address. Final tracing reuses `HIST_BPF_TEXT` and attaches by `addr=impl_func_offset`.

Dependencies/integration/risk/study notes: integration spans Python `ctypes`, libbcc symbol APIs, perf buffers, and BCC uprobes; it is one of the more ABI-sensitive examples. Global mutable state (`resolv_func_addr`, `impl_func_addr`) and “wait for first call” logic mean the script stalls until the symbol is exercised.

## `sources/bcc/examples/tracing/strlen_snoop.py`
Purpose: traces `strlen()` arguments for a single target PID and prints the observed strings from libc calls. It is a PID-filtered, per-call variant of the `strlen` demos.

Important symbols/configuration: the BPF text is patched with a numeric `PID` constant; the eBPF program reads `PT_REGS_PARM1(ctx)` into an 80-byte buffer and emits it with `bpf_trace_printk`. User space filters out its own reader PID (`me = getpid()`).

Dependencies/integration/risk/study notes: relies on `bpf_trace_printk` and on the target calling libc `strlen` through the symbol BCC attaches to. The printed header says `STRLEN`, but the payload is actually the input string, so the example’s labeling is misleading.

## `sources/bcc/examples/tracing/sync_timing.py`
Purpose: measures time between successive `sync` syscalls and prints a message when two syncs occur within one second. It demonstrates temporal state with a single-key hash.

Important symbols/configuration: `BPF_HASH(last)` stores the last timestamp under key `0`; `do_trace()` computes `delta`, prints milliseconds through `bpf_trace_printk`, deletes the old key, then stores the new timestamp. Attachment uses `b.get_syscall_fnname("sync")`.

Dependencies/integration/risk/study notes: this is system-wide, not per-process, so inter-process sync activity is merged into one timeline. The logic intentionally only reports “quick syncs”, dropping longer gaps.

## `sources/bcc/examples/tracing/task_switch.c`
Purpose: kernel-side half of a context-switch counter keyed by previous PID and current PID. It is designed to be loaded from `task_switch.py`.

Important symbols/configuration: `struct key_t { u32 prev_pid; u32 curr_pid; }` indexes `BPF_HASH(stats, ..., 1024)`; `count_sched()` reads `prev->pid` and current PID from `bpf_get_current_pid_tgid()`. Explicit `lookup_or_try_init` plus increment avoids using the convenience macro.

Dependencies/integration/risk/study notes: depends on being attached to a scheduler switch function where `prev` is a `struct task_struct *`. `curr_pid` uses the low 32 bits of `bpf_get_current_pid_tgid()`, which is TGID in many BCC examples only when shifted; here it captures the thread ID portion.

## `sources/bcc/examples/tracing/task_switch.py`
Purpose: user-space loader for `task_switch.c` that attaches a regex kprobe to `finish_task_switch` variants, waits briefly to generate events, then dumps the `stats` map. It demonstrates `src_file=` loading and symbol regex attachment.

Important symbols/configuration: `event_re=r'^finish_task_switch$|^finish_task_switch\.isra\.\d$'` handles compiler-generated symbol suffixes. Output iterates `b["stats"].items()` and prints `prev_pid -> curr_pid` counts.

Dependencies/integration/risk/study notes: it depends on the C file being in the working directory and on the scheduler symbol names matching the regex. The short synthetic wait means output volume is workload-dependent and often sparse.

## `sources/bcc/examples/tracing/tcpv4connect.py`
Purpose: traces successful IPv4 `connect()` attempts at the kernel TCP layer and prints PID, comm, source IP, destination IP, and destination port. It correlates entry and return of `tcp_v4_connect`.

Important symbols/configuration: `currsock` caches `struct sock *` by PID on entry; the return probe reads `PT_REGS_RC(ctx)` and extracts `skc_rcv_saddr`, `skc_daddr`, `skc_dport` from `__sk_common` when `ret == 0`. User space parses tagged `bpf_trace_printk` output and converts addresses with `inet_ntoa`.

Dependencies/integration/risk/study notes: field access depends on kernel socket layout and assumes the socket is populated after a successful connect path. Failed connects are explicitly discarded after entry bookkeeping, so the header comment “all attempts are traced” does not match printed output.

## `sources/bcc/examples/tracing/trace_fields.py`
Purpose: smallest example of emitting a trace line from a kprobe and formatting selected `trace_fields()` columns. It attaches to the `clone` syscall and prints `"Hello, World!"`.

Important symbols/configuration: eBPF program `hello()` only calls `bpf_trace_printk`; user space uses `trace_print(fmt="{1} {5}")` to select PID and message fields. `b.get_syscall_fnname("clone")` abstracts syscall symbol naming.

Dependencies/integration/risk/study notes: integration is entirely through the kernel trace pipe, so this is suited for demonstration only. The hardcoded format string is useful for learning `trace_print` field indexes.

## `sources/bcc/examples/tracing/trace_perf_output.py`
Purpose: demonstrates perf-buffer event delivery instead of trace pipe text, while also checking a BPF-side counter against the number of callbacks received. It traces `clone` syscalls and emits a tiny `{ts, magic}` struct.

Important symbols/configuration: C defines `BPF_PERF_OUTPUT(events)` and `BPF_ARRAY(counters, u64, 10)`; `do_sys_clone()` submits data and increments `counters[0]` with `lock_xadd`. Python `cb()` decodes a matching `ctypes.Structure`, and `atexit` prints kernel/user counts.

Dependencies/integration/risk/study notes: this is the cleanest example here of a structured event ABI between eBPF and Python. It still contains a fallback `bpf_trace_printk` on submit failure, which is helpful for debugging backpressure or buffer issues.

## `sources/bcc/examples/tracing/undump.py`
Purpose: captures UNIX domain socket packet payloads from `unix_stream_read_actor` and prints them either as spaced hex bytes or a wrapped hexdump string. It supports optional PID filtering.

Important symbols/configuration: eBPF uses `BPF_PERCPU_ARRAY(unix_data, struct recv_data_t, 1)` as scratch space and `BPF_PERF_OUTPUT(unix_recv_events)` for delivery; payloads are capped at `MAX_PKT = 512`. Python patches `FILTER_PID`, decodes the perf event struct, and formats payload according to `--hexdump`.

Dependencies/integration/risk/study notes: the script is kernel-layout-sensitive by design, as the header comment states; it dereferences `struct sk_buff` internals and hooks a specific helper function. The local `ret = PT_REGS_RC(ctx)` is unused, suggesting either a copy/paste artifact or unfinished error-path logic.

## `sources/bcc/examples/tracing/urandomread-explicit.py`
Purpose: older tracepoint example that manually defines the tracepoint argument struct and attaches with `attach_tracepoint()`. It prints `got_bits` from `random:urandom_read`.

Important symbols/configuration: `struct urandom_read_args` mirrors the tracepoint format file, and `printarg()` emits `args->got_bits` through `bpf_trace_printk`. User space reads with `trace_fields()` and prints a standard header.

Dependencies/integration/risk/study notes: compared with `urandomread.py`, this version makes the ABI dependency explicit and more brittle. It is useful for studying raw tracepoint argument layout when `TRACEPOINT_PROBE` macros are not used.

## `sources/bcc/examples/tracing/urandomread.py`
Purpose: newer, shorter version of the urandom tracepoint example using `TRACEPOINT_PROBE(random, urandom_read)`. Functionally it is the same demo as the explicit version.

Important symbols/configuration: the BPF program relies on the implicit `args` object provided by `TRACEPOINT_PROBE` and prints `args->got_bits`. The file comment notes kernel support requirements and that this tracepoint was removed after Linux 5.18.

Dependencies/integration/risk/study notes: this is easier to maintain than the explicit struct version, but still tied to a tracepoint that no longer exists on newer kernels. It is best read as historical BCC usage.

## `sources/bcc/examples/tracing/vfsreadlat.c`
Purpose: kernel-side latency histogram for `vfs_read`, designed for pairing with `vfsreadlat.py`. It measures entry-to-return duration per PID and stores log2 microsecond buckets.

Important symbols/configuration: `start` is a `BPF_HASH` keyed by current PID/TID value from `bpf_get_current_pid_tgid()`, and `dist` is a plain `BPF_HISTOGRAM`. `do_entry()` stores `bpf_ktime_get_ns()`, while `do_return()` computes `delta / 1000` before bucketizing.

Dependencies/integration/risk/study notes: the program assumes one in-flight `vfs_read` per key; because the key is the full 32-bit low part, concurrent nested reads in the same thread would collide. It is a classic entry/return latency pattern.

## `sources/bcc/examples/tracing/vfsreadlat.py`
Purpose: user-space driver for `vfsreadlat.c` that periodically prints and clears the latency histogram. It accepts optional `interval` and `count` positional arguments.

Important symbols/configuration: loads `src_file="vfsreadlat.c"`, attaches both `kprobe` and `kretprobe` to `vfs_read`, and uses `b["dist"].print_log2_hist("usecs")`. KeyboardInterrupt sets `do_exit` so a partial histogram is still printed once.

Dependencies/integration/risk/study notes: integration is intentionally split across `.py` and `.c`, unlike most embedded-text examples in this directory. The argument parsing is minimal and uses a broad `except`, which is acceptable for a sample but not robust CLI handling.

## `sources/bcc/examples/usdt_sample/CMakeLists.txt`
Purpose: top-level build entry for the USDT sample subtree. It sets global C++11 warning flags and builds the library and app subprojects.

Important symbols/configuration: `CMAKE_CXX_FLAGS` appends `-std=c++11 -Wall -Weffc++`; `add_subdirectory(...)` brings in `usdt_sample_lib1` and `usdt_sample_app1`. No install rules or option toggles are defined here.

Dependencies/integration/risk/study notes: this file is the anchor for both the generated SDT objects and the app linking flow defined below. Global flag mutation can leak into subdirectories, which is fine for a sample but coarse.

## `sources/bcc/examples/usdt_sample/scripts/bpf_text_shared.c`
Purpose: shared eBPF text fragment for the USDT sample scripts, containing start-probe handling, optional input-prefix filtering, and the `start_hash` correlation map. Other scripts append end-probe logic for specific outputs.

Important symbols/configuration: `filter()` compares an input string against the placeholder `FILTER_STRING`; `start_data_t` stores `operation_id`, `input`, and `start` timestamp. `trace_operation_start()` reads USDT arg 2 as a user string, applies `FILTER_STATEMENT`, reads arg 1 as the operation ID, and updates `start_hash`.

Dependencies/integration/risk/study notes: this file is text-templated by Python via string replacement, so placeholder correctness matters. The filter is prefix-only and fixed-size (`input[64]`), which simplifies verifier behavior but truncates long request strings.

## `sources/bcc/examples/usdt_sample/scripts/lat_avg.py`
Purpose: traces operation start/end USDT probes and maintains a moving average latency per input string. It reuses `bpf_text_shared.c` and extends it with per-input aggregation logic.

Important symbols/configuration: `lat_hash` maps `hash_key_t{input[64]}` to `hash_leaf_t{sample_size,total,average}`; `trace_operation_end()` updates a bounded moving average using `MAX_SAMPLE_SIZE`. CLI options choose PID, interval, sample window, input prefix filter, verbosity, and whether to use the FOLLY probe namespace or the SDT namespace.

Dependencies/integration/risk/study notes: integration depends on `usdt_sample_lib1` exposing matching `operation_start`/`operation_end` or `_sdt` probe names and argument order. The average logic is approximate once the sample window is full, because it subtracts the current average rather than a true oldest sample.

## `sources/bcc/examples/usdt_sample/scripts/lat_dist.py`
Purpose: latency distribution tracer for the same sample operation, keyed by input string and log2 microsecond bucket. It prints histogram snapshots on a timer.

Important symbols/configuration: `dist_key_t` combines `input[64]` with `slot`; `BPF_HISTOGRAM(dist, struct dist_key_t)` stores counts. `trace_operation_end()` looks up `start_hash`, computes `duration / 1000`, sets `slot = bpf_log2l(...)`, deletes the start record, and increments `dist`.

Dependencies/integration/risk/study notes: this shares the same generated BPF start side and USDT probe-name switching as `lat_avg.py`. Unlike many BCC histogram examples, the histogram key includes a string field, so per-input cardinality can grow quickly.

## `sources/bcc/examples/usdt_sample/scripts/latency.py`
Purpose: full event tracer for operation latency, emitting one perf event per request/response pair with IDs, input/output strings, timestamps, and computed duration. It is the richest user-visible USDT sample.

Important symbols/configuration: appended BPF defines `end_data_t` and `BPF_PERF_OUTPUT(operation_event)`; `trace_operation_end()` reads operation ID and output string from USDT args, joins with `start_hash`, computes `duration`, and submits the struct. Python mirrors the struct with `OperationEventData` and prints relative start time plus raw timestamps.

Dependencies/integration/risk/study notes: the event ABI depends on identical field order and sizes between C and `ctypes`. The main loop does not catch `KeyboardInterrupt`, so termination relies on the process being interrupted through `perf_buffer_poll()` behavior.

## `sources/bcc/examples/usdt_sample/usdt_sample.sh`
Purpose: orchestration script for building the USDT sample with GCC and Clang, listing probe metadata, starting the sample app, and exercising multiple BCC tracing scripts against both FOLLY and SDT probes. It doubles as executable documentation.

Important symbols/configuration: creates separate `build_gcc` and `build_clang` trees, calls `tools/tplist.py` and `readelf -n`, launches `usdt_sample_app1` with fixed arguments, then runs `argdist.py`, `latency.py`, `lat_dist.py`, and `lat_avg.py` with and without `-s`. It repeatedly kills tracer processes with `pkill -f "\\-p.${pid}"`.

Dependencies/integration/risk/study notes: depends on a broad external toolchain (`cmake`, `gcc`/`clang`, `dtrace`, BCC tools, sudo/root privileges). The `pkill -f` patterns and unconditional `rm -rf` make it operationally convenient but sloppy for shared environments.

## `sources/bcc/examples/usdt_sample/usdt_sample_app1/CMakeLists.txt`
Purpose: builds the sample executable that generates traceable operations. It is a thin app target wrapper around `main.cpp`.

Important symbols/configuration: `add_executable(usdt_sample_app1 main.cpp)` and `target_link_libraries(... usdt_sample_lib1 pthread)`. There are no app-specific compile options here.

Dependencies/integration/risk/study notes: the link dependency on `usdt_sample_lib1` is the key integration point, since all USDT probe emission lives there. `pthread` is required because the app and library use futures/async work.

## `sources/bcc/examples/usdt_sample/usdt_sample_app1/main.cpp`
Purpose: synthetic workload generator that repeatedly calls `OperationProvider::executeAsync()` with randomized inputs and latencies, allowing BCC USDT scripts to observe realistic concurrent operations. It also prints usage and the process PID for attaching tracers.

Important symbols/configuration: CLI args clamp ranges to `1..50`; `OperationProvider op(minLatMs, maxLatMs)` comes from the sample library. The app maintains a `queue<std::shared_future<OperationResponse>>` plus a background `std::async` consumer that waits on and pops completed futures.

Dependencies/integration/risk/study notes: integration is intentionally through `OperationProvider`, whose implementation emits the USDT probes. There is a concurrency bug risk: `responseQueue.front().get()` is called outside the mutex, so another thread cannot mutate the queue here in current code, but the pattern is still brittle and assumes single producer/single consumer with only the consumer reading front.

## `sources/bcc/examples/usdt_sample/usdt_sample_lib1/CMakeLists.txt`
Purpose: builds the shared library that exposes the operation API and embeds both FOLLY USDT probes and SystemTap SDT probes. It also generates the SDT header and object with `dtrace`.

Important symbols/configuration: exports cache vars for include/src/link directories and generated artifact paths; `add_library(usdt_sample_lib1 SHARED lib1.cpp)` plus `target_include_directories` pulling in a FOLLY tracing header path. Custom targets `_HDR` and `_OBJ` run `dtrace -h` and `dtrace -G`, and the library target depends on both.

Dependencies/integration/risk/study notes: this file encodes the sample’s binary-tooling story: one library with two probe mechanisms. It assumes `dtrace` is present and uses shell commands like `rm -f`/`rm -rf` directly, which are portable enough for the intended Linux sample but not especially CMake-native.

## `sources/bcc/examples/usdt_sample/usdt_sample_lib1/include/usdt_sample_lib1/lib1.h`
Purpose: public API for the sample library, defining request/response wrappers and an asynchronous provider class. This is the consumer-facing interface used by `main.cpp`.

Important symbols/configuration: `OperationRequest` and `OperationResponse` are simple owning string wrappers; `OperationProvider` stores an RNG (`std::mt19937`, `std::uniform_int_distribution<>`) and exposes `executeAsync(const OperationRequest&)`. Constructor parameters define the simulated latency range.

Dependencies/integration/risk/study notes: the header intentionally exposes no tracing details; USDT is an internal implementation concern. It is useful to study alongside `lib1.cpp` to see where the tracepoints are injected relative to the public API.

## `sources/bcc/examples/usdt_sample/usdt_sample_lib1/src/lib1.cpp`
Purpose: implementation of the sample operation provider, including both FOLLY and SystemTap SDT probe emissions around the logical operation. This is the source the Python USDT scripts are actually targeting.

Important symbols/configuration: `executeAsync()` increments a static atomic `operationIdCounter`, fires `FOLLY_SDT(usdt_sample_lib1, operation_start, ...)` and optionally `USDT_SAMPLE_LIB1_SDT_OPERATION_START_SDT(...)`, sleeps for a randomized latency inside an async task, builds `resp_<input>`, then emits corresponding end probes. Probe names and argument order are the ABI consumed by the tracing scripts.

Dependencies/integration/risk/study notes: depends on FOLLY `StaticTracepoint.h` and the generated `lib1_sdt.h`. Study note: both probe systems are emitted at the same logical points, making this file the clearest reference for how the `_sdt` and non-`_sdt` Python scripts should correlate.

## `sources/bcc/examples/usdt_sample/usdt_sample_lib1/src/lib1_sdt.h`
Purpose: generated SystemTap/DTrace wrapper header declaring semaphores and macros for the SDT probe points. It is not hand-authored logic, but it defines the probe macro ABI used by `lib1.cpp`.

Important symbols/configuration: provides `USDT_SAMPLE_LIB1_SDT_OPERATION_START_SDT_ENABLED()`, `USDT_SAMPLE_LIB1_SDT_OPERATION_START_SDT(...)`, and matching `_END_` forms, backed by `DTRACE_PROBE2`. Semaphore symbols are placed in the `.probes` section.

Dependencies/integration/risk/study notes: generated-file status means it should usually be treated as build output, though this repository includes a checked-in copy. Any changes to the `.d` probe definition file would regenerate this ABI surface.

## `sources/bcc/introspection/CMakeLists.txt`
Purpose: build configuration for the `bps` introspection utility. It selects include paths and link libraries depending on whether an external libbpf package is used.

Important symbols/configuration: options `INSTALL_INTROSPECTION` and `BPS_LINK_RT`; `bps_libs_to_link` prefers `bpf-shared ${LIBBPF_LIBRARIES}` when `CMAKE_USE_LIBBPF_PACKAGE && LIBBPF_FOUND`, otherwise `bpf-static`, then appends `elf z` and optionally `rt`. `add_executable(bps bps.c)` and `install(TARGETS bps ...)` finish the target.

Dependencies/integration/risk/study notes: this file bridges the legacy BCC tree and libbpf-backed introspection functionality. The include-path branch shows that `bps.c` is expected to compile both against bundled libbpf UAPI headers and packaged libbpf installs.

## `sources/bcc/introspection/bps.c`
Purpose: command-line “BPF Program Snapshot” tool that lists loaded BPF programs or prints one program’s details plus associated maps. It is a standalone C utility using libbpf APIs, not a BCC Python script.

Important symbols/configuration: `prog_type_strings` and `map_type_strings` map known enum values to display names; `print_all_progs()` iterates `bpf_prog_get_next_id`, and `print_one_prog()` fetches `bpf_prog_info`, retries once if `nr_map_ids` exceeds the provisional array, then prints `bpf_map_info` for each referenced map. Error handling is centralized in `handle_get_next_errno()` and `usage()`.

Dependencies/integration/risk/study notes: depends on kernel support for BPF introspection APIs and on sufficient privilege (`CAP_SYS_ADMIN` per error text). There is a likely bug in `print_one_prog()`: `bpf_map_get_fd_by_id()` failure checks `errno == -ENOENT`, but `errno` is normally positive.

## `sources/bcc/libbpf-tools/Makefile`
Purpose: primary build/install Makefile for the libbpf-tools suite, covering skeleton generation, libbpf bootstrap, optional blazesym integration, app aliases, and installation. It is the central build orchestration for many standalone C/libbpf tools.

Important symbols/configuration: defines output directories, toolchain vars (`CLANG`, `LLVM_STRIP`, `BPFTOOL`, `LIBBPF_SRC`), app lists (`APPS`, `BZ_APPS`, aliases), common objects, and architecture normalization logic for `ARCH`. Pattern rules compile `.bpf.c` to BPF objects, generate `.skel.h` via bpftool, compile user-space `.c`, build bundled `libbpf.a`, and optionally vendor `libblazesym_c.a`.

Dependencies/integration/risk/study notes: this file integrates multiple subsystems: vendored `bpftool`, bundled libbpf, optional Rust/cargo-based blazesym, and optional `btfhub-archive` cloning for minimal CORE BTFs. It is strict (`-Werror`, `-Werror=undef`) and architecture-gated, so build portability issues will surface early.
