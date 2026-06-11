## `sources/bcc/tests/python/test_clang.py`
- Purpose: broad compiler/regression suite for BCC’s Clang-to-eBPF pipeline. It exercises parsing, probe-rewrite logic, map declarations, helper/macro handling, probe attachment APIs, and Python table marshaling.
- Important symbols/configuration: `TestClang`; many inline `BPF(text=...)` programs; kernel gating via `@skipUnless(kernel_version_ge(...))`; rw-engine gating via `lib.bpf_module_rw_engine_enabled()`. `redirect_stderr()` captures compiler warnings for `bpf_trace_printk` validation.
- Dependencies: `bcc.BPF`, `BPFAttachType`, `BPFProgType`, `bcc.libbcc.lib`, `ctypes`, `utils.kernel_version_ge`, kernel headers referenced inside embedded C.
- Integration role: this is the main Python-side acceptance suite for BCC’s source rewriter and loader. It covers kprobes, tracepoints, LSM probes, cgroup sockopt programs, shared/exported maps, map string formatting/scanning, array/member dereference rewriting, and error paths.
- Risks: highly environment-sensitive. Many tests depend on exact kernel versions, helpers, symbols, and LLVM/rewriter behavior; some are intentionally tolerant of compile failure (`test_probe_unnamed_union_deref`). Failures here often indicate verifier/rewriter drift, not just API breakage.
- Study notes: read it as a catalog of supported C constructs. The repeated “probe_read” cases show what BCC auto-rewrites versus what must stay explicit with `bpf_probe_read_kernel()`.

## `sources/bcc/tests/python/test_clang_complex.c`
- Purpose: nontrivial socket/classifier test program used by `test_clang.py::test_complex` to stress parsing and codegen on realistic packet-processing control flow.
- Important symbols/configuration: multiple maps (`fwd_map`, `config_map`, `macaddr_map`, `slave_map`); `handle_packet(struct __sk_buff *skb)`; layered parsing via `cursor_advance`; `goto`-based protocol dispatch; checksum helpers `incr_cksum_l3/l4`.
- Dependencies: `<bcc/proto.h>` for protocol structs/macros and helper wrappers; BCC map macros; TC-style `__sk_buff` context.
- Integration role: validates that BCC can compile a larger program with bitfields, map lookups/updates, packet header mutation, nested protocol parsing, and mixed RX/TX logic.
- Risks: assumes BCC packet helper abstractions and mutable packet headers remain supported. Control flow is dense; verifier behavior or header layout changes could break it.
- Study notes: good reference for classic BCC packet-parsing style before CO-RE. The program doubles as a coverage test for parser rewrites around labels, gotos, and map value copies.

## `sources/bcc/tests/python/test_debuginfo.py`
- Purpose: tests kernel/user symbol resolution and external debuginfo discovery through GNU debuglink and build-id mechanisms.
- Important symbols/configuration: `TestKSyms`, `Harness`, `TestDebuglink`, `TestBuildid`; `grab_sym()` scans `/proc/kallsyms`; `SymbolCache.resolve()` / `resolve_name()` are the core APIs under test.
- Dependencies: `bcc.SymbolCache`, `bcc.BPF`, `subprocess`, `objcopy`, `strip`, `nm`, `g++`; local `dummy.cc` binary is assumed to exist alongside tests.
- Integration role: exercises BCC symbolization paths used by stack traces, uprobes, and user-space symbol lookup, including stripped binaries with detached debuginfo.
- Risks: mutates `/usr/lib/debug/.build-id/...` in `TestBuildid`; assumes toolchain utilities and permissions. The `mayFail` annotations show known CI instability.
- Study notes: `Harness` isolates the common lifecycle: build dummy, split debuginfo, strip binary, launch process, then resolve mangled and demangled names.

## `sources/bcc/tests/python/test_disassembler.py`
- Purpose: validates BCC’s instruction disassembler and map layout decoder.
- Important symbols/configuration: `BPFInstr` mirrors raw eBPF instruction layout; `TestDisassembler.opcodes` maps opcode bytes to expected disassembly formats; `format_instr()` normalizes immediates/offsets.
- Dependencies: `bcc.BPF`, `bcc.disassembler`, `ctypes`, `random`.
- Integration role: covers two layers: whole-function disassembly via `BPF.disassemble_func()` and raw instruction decoding via `disassembler.disassemble_str()`. Also validates `decode_table()` struct pretty-printing.
- Risks: opcode table is explicit and brittle; any disassembler format change will break many assertions even if semantics stay correct.
- Study notes: useful reference for expected textual ISA rendering and for BCC’s Python-side map introspection output shape.

## `sources/bcc/tests/python/test_dump_func.py`
- Purpose: smoke test for raw bytecode dumping of a compiled BPF function.
- Important symbols/configuration: `TestDumpFunc.test_return` compiles `int entry(void) { return 1; }` and compares `b.dump_func(b"entry")` against expected 16-byte instruction encoding.
- Dependencies: `bcc.BPF`.
- Integration role: verifies exact binary emission path, not just high-level loading/disassembly.
- Risks: tightly coupled to instruction encoding and optimizer output; even harmless codegen changes could alter expected bytes.
- Study notes: the expected blob corresponds to `r0 = 1; exit`.

## `sources/bcc/tests/python/test_flags.py`
- Purpose: tests map creation flags exposed through BCC table wrappers.
- Important symbols/configuration: `BPF_F_TABLE("lru_hash", ..., BPF_F_NO_COMMON_LRU)` and `BPF_F_TABLE("hash", ..., BPF_F_NO_PREALLOC)`; assertions on `t.flags`.
- Dependencies: `bcc.BPF`.
- Integration role: ensures macro-level map flag arguments survive through compilation and Python table metadata.
- Risks: assumes flag numeric values `2` and `1`; failures may come from ABI drift in exposed constants or wrapper behavior.
- Study notes: short but useful for understanding how nondefault map flags are plumbed through BCC macros.

## `sources/bcc/tests/python/test_histogram.py`
- Purpose: exercises `BPF_HISTOGRAM` map helpers for scalar, struct, and composite keys plus Python-side histogram rendering.
- Important symbols/configuration: `hist1`, `mk_hist`; use of `increment()` and `atomic_increment()` with `bpf_log2l()`; custom `print_log2_hist()` callbacks in `test_multiple_key`.
- Dependencies: `bcc.BPF`, `ctypes`, `random`, `time`.
- Integration role: validates both eBPF-side histogram update helpers and Python-side aggregation/printing APIs, including keyed histograms with task names and structured dimensions.
- Risks: output methods are called but mostly not asserted, so regressions in formatting may slip through. Some tests depend on kernel activity from kprobes.
- Study notes: demonstrates three common histogram patterns in BCC: plain power-of-two buckets, composite keys, and string-tagged histograms.

## `sources/bcc/tests/python/test_license.py`
- Purpose: checks BPF license declaration handling and helper restrictions.
- Important symbols/configuration: `gpl_only_text` uses GPL-only helper path (`perf_submit` / `bpf_ktime_get_ns` combo under BCC expectations); `license()` emits `#define BPF_LICENSE ...`; several `expectedFailure` tests cover unsupported/incorrect declaration routes.
- Dependencies: `bcc.BPF`, kprobe attach/detach on `read` syscall.
- Integration role: ensures license text embedded in source, rather than CFLAGS, is interpreted correctly by BCC/kernel loader.
- Risks: semantic boundary between GPL-compatible and proprietary behavior is kernel/helper dependent. The expected-failure cases encode current limitations rather than desired success.
- Study notes: this file is mostly about loader metadata, not runtime logic.

## `sources/bcc/tests/python/test_lpm_trie.py`
- Purpose: validates `BPF_LPM_TRIE` behavior for IPv4 and IPv6 longest-prefix matching.
- Important symbols/configuration: Python `KeyV4` / `KeyV6` mirror map key layout with leading `prefixlen`; test programs define `struct key_v4/key_v6` and insert overlapping prefixes.
- Dependencies: `bcc.BPF`, `ctypes`, `netaddr.IPAddress`, kernel >= 4.11.
- Integration role: checks both map declaration support and correct Python key marshaling for trie lookups.
- Risks: IPv6 key representation uses `c_ushort * 8`, matching `IPAddress.words`; endianness/layout assumptions matter.
- Study notes: the tests clearly show lookup semantics: query keys use full-length prefixes, stored keys use prefix lengths to select the best match.

## `sources/bcc/tests/python/test_lru.py`
- Purpose: tests LRU hash and LRU percpu hash map semantics.
- Important symbols/configuration: `BPF_TABLE("lru_hash", ...)` and `BPF_TABLE("lru_percpu_hash", ...)`; `lookup_or_try_init`; Python reductions `sum`, `average`, `max`.
- Dependencies: `bcc.BPF`, `ctypes`, `multiprocessing`, `os`.
- Integration role: covers eviction behavior, map length expectations, percpu leaf initialization, and Python-side aggregation helpers for percpu maps.
- Risks: LRU eviction is intentionally nondeterministic in batch terms; the plain LRU test asserts `< 1024`, not exact size. Runtime activity depends on `clone` probe firing.
- Study notes: the percpu test is a compact example of initializing an entire percpu leaf array from Python.

## `sources/bcc/tests/python/test_map_batch_ops.py`
- Purpose: validates batch lookup/update/delete operations on BPF hash maps.
- Important symbols/configuration: `MAPSIZE`, `SUBSET_SIZE`; helpers `items_lookup_batch()`, `items_lookup_and_delete_batch()`, `items_delete_batch()`, `items_update_batch()`.
- Dependencies: `bcc.BPF`, `ctypes`, kernel >= 5.6.
- Integration role: tests Python bindings around newer kernel batch-map APIs, including subset key/value array preparation with ctypes.
- Risks: depends on stable ordering only after explicit Python sorting by key. A falsey `count` parameter is treated as default, so `0` cannot be requested intentionally.
- Study notes: this is the clearest reference for calling BCC batch APIs from Python user space.

## `sources/bcc/tests/python/test_map_in_map.py`
- Purpose: exercises map-in-map support for hash-of-maps and array-of-maps, including custom outer keys.
- Important symbols/configuration: `BPF_HASH_OF_MAPS`, `BPF_ARRAY_OF_MAPS`; Python `CustomKey`; inner maps `ex1` / `ex2`; control map `cntl` selects active inner map.
- Dependencies: `bcc.BPF`, `ctypes`, `os`, kernel >= 4.11.
- Integration role: verifies that outer maps can store inner-map FDs and that eBPF code can resolve the selected inner map and mutate it through helper calls.
- Risks: runtime depends on attaching to `getuid`; uses Python `assert` instead of unittest assertions in places. Cleanup deletes hash-of-maps entries but not array-of-maps assignments.
- Study notes: demonstrates the BCC pattern where map-in-map manipulation from Python is done by storing `get_fd()` results.

## `sources/bcc/tests/python/test_percpu.py`
- Purpose: tests percpu array/hash declarations, percpu aggregation helpers, and custom reducers.
- Important symbols/configuration: `MONITORED_SYSCALL=b"execve"`; `BPF_PERCPU_ARRAY`, `BPF_PERCPU_HASH`; `stats_map.sum/average/max`; custom reducer in `test_struct_custom_func`.
- Dependencies: `bcc.BPF`, `multiprocessing`, `os`.
- Integration role: validates leaf-array marshaling for percpu maps and Python-side reduction across CPUs.
- Risks: `test_struct_custom_func` uses `reducer=lambda x,y: stats_map.sLeaf(...)` before `stats_map` is bound, relying on late closure behavior; the initialization loop `for i in ini: i = ...` does not mutate the array, so zero-init likely comes from default allocation.
- Study notes: useful for studying the difference between percpu scalar leaves and custom-struct reductions in BCC.

## `sources/bcc/tests/python/test_perf_event.py`
- Purpose: tests `BPF_PERF_ARRAY` integration with hardware perf counters.
- Important symbols/configuration: `cnt1.perf_read(CUR_CPU_IDENTIFIER)`, histogram `dist`, and `open_perf_event(PerfType.HARDWARE, PerfHWConfig.CPU_CYCLES, pid=mypid)`.
- Dependencies: `bcc`, `ctypes`, `multiprocessing`, `os`; PMU support required.
- Integration role: covers the path where eBPF reads a perf event fd through a perf array map and user space wires that map to hardware counters.
- Risks: hardware events are often unavailable in VMs/containers; only `errno == 2` is explicitly translated to skip.
- Study notes: the BPF program snapshots counter values on syscall entry/exit and histograms deltas, showing the canonical perf-array usage pattern.

## `sources/bcc/tests/python/test_probe_count.py`
- Purpose: validates probe accounting, regex attachment counting, auto-attached probe naming, quota failures, and nonexistent-symbol failures.
- Important symbols/configuration: `BPF.num_open_kprobes()`, global `_get_num_open_probes()`, `TRACEFS/available_filter_functions`, automatic `kprobe__schedule` / `kretprobe__schedule`.
- Dependencies: `bcc.BPF`, `TRACEFS`, filesystem access under tracefs.
- Integration role: tests BCC bookkeeping around attach/detach, not BPF program logic itself.
- Risks: counts depend on current kernel symbol inventory and tracefs contents. Regex attachments to `.*` intentionally exceed quotas and raise.
- Study notes: good reference for distinguishing per-instance probe counts from process-global open-probe tracking.

## `sources/bcc/tests/python/test_queuestack.py`
- Purpose: tests queue/stack map wrappers introduced for kernel >= 4.20.
- Important symbols/configuration: `BPF_STACK(stack, u64, 10)` and `BPF_QUEUE(queue, u64, 10)`; methods `push`, `peek`, `pop`, `values`.
- Dependencies: `bcc.BPF`, `ctypes`.
- Integration role: validates Python-side type checking and FIFO/LIFO behavior over queue/stack BPF map abstractions.
- Risks: uses plain `assert` in places; exception types on type mismatch/empty access are part of API contract here.
- Study notes: compact illustration of how these map types differ from ordinary key/value maps in BCC’s Python API.

## `sources/bcc/tests/python/test_ringbuf.py`
- Purpose: tests ring buffer map support and both output styles: direct `ringbuf_output()` and reserve/submit/discard APIs.
- Important symbols/configuration: `BPF_RINGBUF_OUTPUT(events, 8)`; `open_ring_buffer(cb)`; `ring_buffer_poll()` vs `ring_buffer_consume()`; `ringbuf_query(BPF_RB_RING_SIZE)`.
- Dependencies: `bcc.BPF`, `ctypes`, `subprocess`, kernel >= 5.8.
- Integration role: validates event delivery and callback decoding for BCC’s ring buffer wrapper, including discard semantics and query helpers.
- Risks: uses real syscall activity via `sleep 0.1`; timing-sensitive. `PAGE_SIZE` in the query test is a program parameter, not the host page size.
- Study notes: this is the main reference for BCC ringbuf usage patterns in Python.

## `sources/bcc/tests/python/test_rlimit.py`
- Purpose: validates optional RLIMIT_MEMLOCK raising during BPF object creation on pre-5.11 kernels.
- Important symbols/configuration: `allow_rlimit=False/True`; large `BPF_HASH(unused, ..., 65536)` to force memlock pressure.
- Dependencies: `bcc.BPF`, `resource`, kernel version check inverted because newer kernels account map memory to memcg instead.
- Integration role: covers loader-side resource-limit behavior rather than program behavior.
- Risks: process-global rlimit mutation can leak if the test aborts before reset. Kernel behavior changed materially after 5.11, hence the class-level skip.
- Study notes: useful when diagnosing why BPF load succeeds locally but fails under constrained CI.

## `sources/bcc/tests/python/test_shared_table.py`
- Purpose: verifies that an externally referenced map stays usable after the consumer BPF object is closed.
- Important symbols/configuration: `BPF_TABLE_PUBLIC("array", ...)` in `b1` and `BPF_TABLE("extern", ...)` in `b2`; `with BPF(...) as b2`.
- Dependencies: `bcc.BPF`, `ctypes`.
- Integration role: tests shared-map lifetime and ownership semantics across BPF module instances.
- Risks: assumes extern references do not own or close the underlying map FD on module teardown.
- Study notes: this is the simplest example of BCC’s public/extern map linkage model.

## `sources/bcc/tests/python/test_stackid.py`
- Purpose: tests stack-trace map collection for kernel stacks and build-id-backed user stacks.
- Important symbols/configuration: `BPF_STACK_TRACE`, `BPF_STACK_TRACE_BUILDID`, `get_stackid(ctx, flags)`, `b.add_module(Get_libc_path())`, `b.ksym` / `b.sym`.
- Dependencies: `bcc`, `os`, `subprocess`, `utils.mayFail`, kernel >= 4.6 / 4.17.
- Integration role: validates stack ID capture, stack trace map lookup, and later symbolization.
- Risks: highly CI/environment sensitive; exact symbols and user stack availability vary. `Get_libc_path()` shells out through `/proc/self/maps`.
- Study notes: the second test shows the extra user-space symbolization step: add the module, then decode build-id trace entries.

## `sources/bcc/tests/python/test_stat1.c`
- Purpose: packet-counting socket filter that aggregates RX/TX counts per normalized IP pair.
- Important symbols/configuration: `struct IPKey`, `struct IPLeaf`, `BPF_HASH(stats, ..., 256)`, `on_packet(struct __sk_buff *skb)`, `lock_xadd` on `rx_pkts/tx_pkts`.
- Dependencies: `<bcc/proto.h>` packet parser helpers and protocol structs.
- Integration role: companion source for `test_stat1.py`; tests map lookup-or-init, packet parsing, VLAN handling, and atomic increments in a socket filter context.
- Risks: only handles IPv4 and a narrow VLAN branch; normalizes direction by comparing `dst`/`src`, which is test-specific logic rather than generic flow tracking.
- Study notes: good minimal example of stateful packet accounting in classic BCC C.

## `sources/bcc/tests/python/test_stat1.py`
- Purpose: runtime test harness for `test_stat1.c` using a raw socket on `eth0`.
- Important symbols/configuration: command-line `arg1/arg2` passed into `BPF(...)`; `attach_raw_socket(fn, b"eth0")`; map CRUD tests after `ping -f -c 100`.
- Dependencies: `bcc.BPF`, `netaddr.IPAddress`, `subprocess.check_call`, preconfigured `eth0` test namespace/environment.
- Integration role: validates end-to-end packet capture plus Python map operations such as `del`, `clear`, `popitem`, zero-value keys.
- Risks: depends on the wrapper namespace setup and a reachable `172.16.1.1`. The constructor call `BPF(arg1.encode(), arg2.encode(), debug=0)` relies on BCC’s positional API rather than explicit keywords.
- Study notes: besides networking, this file doubles as a table-wrapper API test.

## `sources/bcc/tests/python/test_tools_memleak.py`
- Purpose: integration test for the `tools/memleak.py` CLI against a purpose-built leaking process.
- Important symbols/configuration: `setUpModule()` compiles `test_tools_memleak_leaker_app.c`; `cfg.cmd_format` wraps `memleak.py` with `stdbuf` and `timeout`; `run_leaker()` waits for the first snapshot before triggering the leak.
- Dependencies: `gcc`, `subprocess`, `tempfile`, `platform`, `utils.kernel_version_ge`, the `memleak.py` tool.
- Integration role: tests the shipped CLI tool end to end, including attachment timing and leak-size reporting for several allocator APIs.
- Risks: relies on output text containing `"with outstanding allocations"` and later lines with `"byte"`; fragile to CLI output changes. Process cleanup is minimal.
- Study notes: the handshake over child stdin is deliberate so probes are attached before the allocation happens.

## `sources/bcc/tests/python/test_tools_memleak_leaker_app.c`
- Purpose: helper binary that intentionally leaks memory through multiple libc allocation APIs.
- Important symbols/configuration: `generate_leak(kind, amount)` branches on `malloc`, `calloc`, `realloc`, `posix_memalign`, `valloc`, `memalign`, `pvalloc`, `aligned_alloc`, and a `no_leak` path.
- Dependencies: libc allocation APIs, stdin `read()` synchronization.
- Integration role: deterministic target for `test_tools_memleak.py`; it waits on stdin so the tracer can attach first.
- Risks: uses deprecated/nonportable allocators like `valloc`, `pvalloc`, `memalign`; return values are printed but not validated.
- Study notes: intentionally simple; the only test contract is “emit exactly one large outstanding allocation.”

## `sources/bcc/tests/python/test_tools_smoke.py`
- Purpose: broad smoke suite for many installed BCC tools, mostly checking that they start, attach, and exit under timeout.
- Important symbols/configuration: `TOOLS_DIR` fallback; `run_with_duration()` for self-terminating tools; `run_with_int()` for SIGINT/SIGKILL-driven termination; many kernel-version and `mayFail` guards.
- Dependencies: `subprocess`, `/proc/modules`, numerous tools under `tools/`, kernel feature availability.
- Integration role: guards the packaging/CLI surface of the tools collection rather than deep correctness.
- Risks: intentionally shallow; many tests are skipped, empty, or only assert acceptable return codes. `kmod_loaded()` returns after the first line, so module detection is buggy unless the target module is first in `/proc/modules`.
- Study notes: useful inventory of tool entrypoints and their minimum kernel assumptions.

## `sources/bcc/tests/python/test_trace2.c`
- Purpose: minimal kprobe program counting occurrences keyed by first function argument pointer.
- Important symbols/configuration: `struct Ptr`, `struct Counters`, `BPF_HASH(stats, ..., 1024)`, `PT_REGS_PARM1(ctx)`, `lookup_or_try_init`.
- Dependencies: `<linux/ptrace.h>`.
- Integration role: standalone sample/fixture for pointer-keyed aggregation and map-update idioms.
- Risks: increments `val->stat1++` nonatomically; okay for test/demo, not for contended production use.
- Study notes: contrasts with `test_trace2.py`, which embeds a variant using `__int128`.

## `sources/bcc/tests/python/test_trace2.py`
- Purpose: Python harness for a similar pointer-keyed scheduler probe, but with a leaf containing padding plus `__int128`.
- Important symbols/configuration: inline `text` defines `struct Counters { char unused; __int128 stat1; }`; attaches to `finish_task_switch`; prints the two 64-bit halves of `stat1`.
- Dependencies: `bcc.BPF`, `time.sleep`.
- Integration role: tests compilation and Python decoding of 128-bit fields in map values under real probe traffic.
- Risks: no assertions beyond successful iteration/print; mainly a smoke test. `b` is not kept on `self`, relying on attached probes/table references staying alive.
- Study notes: useful for seeing how BCC exposes `__int128` as a two-element sequence in Python.

## `sources/bcc/tests/python/test_trace3.c`
- Purpose: block-I/O latency tracker using request pointer keys and a manually computed quasi-log histogram.
- Important symbols/configuration: maps `requests` and `latency`; helpers `log2()` / `log2l()`; probes `probe_blk_start_request` and `probe_blk_update_request`; slot formula compresses a wide latency range into `SLOTS=100`.
- Dependencies: `<linux/ptrace.h>`, `<linux/blkdev.h>`.
- Integration role: demonstrates a more manual histogram strategy than `BPF_HISTOGRAM`, and serves as fixture for `test_trace3.py`.
- Risks: depends on specific block-layer probes and request field names. Uses manual pointer-keyed correlation with potential missed-entry drops.
- Study notes: good example of pre-helper histogram bucketing math in BCC C code.

## `sources/bcc/tests/python/test_trace3.py`
- Purpose: runtime harness for `test_trace3.c`, generating real block I/O with `dd` and checking map iteration consistency.
- Important symbols/configuration: loads source file from argv; conditionally attaches `blk_start_request`; always attaches `blk_mq_start_request` and `blk_update_request`; checks `len(list(keys)) == len(map)`.
- Dependencies: `bcc.BPF`, `subprocess`, file writes to `/opt/trace3.txt`.
- Integration role: end-to-end validation of block request start/completion tracing and histogram map usability from Python.
- Risks: assumes writable `/opt` hitting real disk rather than tmpfs. Uses live kernel block symbols, so portability is limited.
- Study notes: the conditional `BPF.get_kprobe_functions(b"blk_start_request")` pattern mirrors common tool fallback logic.

## `sources/bcc/tests/python/test_trace4.py`
- Purpose: tests regex-based kprobe and kretprobe attachment behavior.
- Important symbols/configuration: map `stats`; `hello` and `goodbye`; regex built from `self.b.get_syscall_prefix() + b"bp.*"`; second test attaches to `^tcp_enter_cwr.*` to check name escaping/period handling.
- Dependencies: `bcc.BPF`.
- Integration role: validates regex probe expansion and that return probes can coexist with entry probes on multiple matched symbols.
- Risks: assertion thresholds depend on how many `bpf`-prefixed syscalls/probes fire during setup. Not a deep semantic test.
- Study notes: useful when studying how BCC normalizes syscall prefixes across architectures.

## `sources/bcc/tests/python/test_trace_maxactive.py`
- Purpose: verifies `maxactive` parameter plumbing for kretprobes.
- Important symbols/configuration: same small `stats` map pattern as `test_trace4.py`; `attach_kretprobe(..., maxactive=128)`.
- Dependencies: `bcc.BPF`.
- Integration role: specifically covers a kretprobe configuration knob that matters for concurrent function instances.
- Risks: only checks that attachment works and events fire; it does not validate saturation behavior around `maxactive`.
- Study notes: this is essentially a configuration smoke test.

## `sources/bcc/tests/python/test_tracepoint.py`
- Purpose: tests tracepoint probe generation and `TP_DATA_LOC_READ_CONST` support.
- Important symbols/configuration: `TRACEPOINT_PROBE(sched, sched_switch)` increments per-`next_pid`; second test captures `sched_process_exec.filename` into a fixed struct field.
- Dependencies: `bcc`, `sleep`, `subprocess`, kernel >= 4.7.
- Integration role: validates both simple tracepoint args access and data-loc string extraction macros.
- Risks: depends on live scheduler/exec activity and kernel tracepoint field layouts.
- Study notes: the second test is a practical template for copying tracepoint variable-length strings into map values.

## `sources/bcc/tests/python/test_uprobes.py`
- Purpose: end-to-end uprobe/uretprobe tests on shared libraries, binaries, and mount-namespace-isolated paths.
- Important symbols/configuration: array `stats`, helper `incr`; probes on `malloc_stats`, Python `_start`, and `/tmp/libz.so.1:zlibVersion` inside a child mount namespace.
- Dependencies: `bcc`, `ctypes`, `subprocess`, `shutil`, `ldconfig`, namespace syscalls through libc.
- Integration role: covers symbol resolution by library name/path, PID filtering, detach APIs, and mount-namespace path resolution.
- Risks: `mount_namespace` test is complex and permission-sensitive. Library lookup logic scans `ldconfig -p` output heuristically.
- Study notes: strong reference for real-world uprobe attachment variants, especially namespace-relative library paths.

## `sources/bcc/tests/python/test_uprobes2.py`
- Purpose: minimal regression test for attaching a uprobe to a freshly built shared object with a fixed text segment.
- Important symbols/configuration: compiles a shared library exporting `fun`; BPF text contains `trace_fun_call`; `attach_uprobe(name=self.ftemp.name.encode(), sym=b"fun", ...)`.
- Dependencies: `gcc`, `subprocess.Popen`, `tempfile`, `bcc.BPF`.
- Integration role: isolates attach-time symbol handling without runtime event validation.
- Risks: no cleanup of the temp file in the shown code; only attachment success is tested.
- Study notes: likely guards against prior relocation/base-address issues in uprobes.

## `sources/bcc/tests/python/test_usdt.py`
- Purpose: comprehensive USDT test with multiple probes, mixed scalar and pointer/string arguments, and perf-buffer event decoding.
- Important symbols/configuration: test app emits `FOLLY_SDT(test, probe_point_N, ...)`; BPF side uses `bpf_usdt_readarg()` and `bpf_usdt_readarg_p()` into five event structs.
- Dependencies: `bcc.BPF`, `USDT`, `gcc`, bundled `include/folly/tracing/StaticTracepoint.h`, `ctypes`, `subprocess`.
- Integration role: validates USDT enabling by PID, verifier-generated argument plumbing, and perf output delivery.
- Risks: relies on Folly static tracepoint headers being present in the test tree. Event validation only covers probes 1-3; probes 4-5 are printed, not asserted.
- Study notes: the paired app/BPF snippets are a strong template for user-space static tracing with mixed argument types.

## `sources/bcc/tests/python/test_usdt2.py`
- Purpose: tests multiple USDT contexts from different PIDs and BPF-side PID filtering.
- Important symbols/configuration: three app instances emit different integer values; two `USDT` contexts enable different subsets of probes; `FILTER` placeholder becomes `pid == self.app.pid`.
- Dependencies: `bcc.BPF`, `USDT`, `gcc`, `ctypes`, temp executable.
- Integration role: verifies that multiple USDT contexts can be compiled together and that events from specific traced PIDs/probes land in the intended perf outputs.
- Risks: comments and assertions reflect that some events should remain absent; understanding expected zeros is important. Third process is intentionally untraced.
- Study notes: useful example of composing several USDT contexts into one BPF program.

## `sources/bcc/tests/python/test_usdt3.py`
- Purpose: tests duplicate probe names across the main binary and linked shared objects.
- Important symbols/configuration: `record_val()` emits `test:probe` and `test_dup_name:probe`; `record_a`, `record_b`, and main all call into it; only `u.enable_probe("test:probe", ...)` is enabled.
- Dependencies: temp source generation, `gcc`, shared libraries, `LD_LIBRARY_PATH`, `bcc.BPF`, `USDT`.
- Integration role: verifies discovery/attachment of same USDT provider:probe across multiple ELF objects in one process.
- Risks: shell-driven build/cleanup via `os.system`; no assertions on `test_dup_name`, only on observed values 1/2/3 and absence of others.
- Study notes: this is the most targeted USDT symbol-discovery regression in the set.

## `sources/bcc/tests/python/test_utils.py`
- Purpose: small unit test for generic Python utilities in `bcc.utils`.
- Important symbols/configuration: `get_online_cpus()` vs `multiprocessing.cpu_count()`; `detect_language(candidates, os.getpid())`.
- Dependencies: `bcc.utils`, `multiprocessing`, `os`.
- Integration role: sanity-checks non-BPF helper functions used by tools and bindings.
- Risks: assumes every CPU is online and that language detection classifies the current process as `"python"`.
- Study notes: very lightweight; mainly guards utility API existence/basic behavior.

## `sources/bcc/tests/python/test_xlate1.c`
- Purpose: traffic translator for ARP/IP/TCP/UDP packets driven by an `xlate` map.
- Important symbols/configuration: `struct IPKey`, `struct IPLeaf`, `BPF_HASH(xlate, ..., 1024)`; packet parser branches for Ethernet/VLAN/ARP/IP; checksum updates through `incr_cksum_l3/l4`; per-entry packet counters.
- Dependencies: `<bcc/proto.h>`, packet rewrite helpers, `__sk_buff` TC action context.
- Integration role: companion program for `test_xlate1.py`; exercises mutable packet rewriting and checksum maintenance on both L3 and L4 headers.
- Risks: copies map value into local `xleaf` and uses `xleaf.xdip` as “rewrite happened” flag; logic assumes nonzero translated destination. Limited protocol coverage.
- Study notes: representative BCC TC-action program for stateless NAT-style translations.

## `sources/bcc/tests/python/test_xlate1.py`
- Purpose: integration harness for the translator in `test_xlate1.c`, including network reconfiguration and TC filter setup.
- Important symbols/configuration: loads source from argv; attaches as `BPF.SCHED_ACT`; uses `pyroute2.IPRoute` to replace `eth0` address, add ingress/egress qdiscs, and install BPF actions; populates `xlate` map then pings.
- Dependencies: `bcc.BPF`, `pyroute2`, `netaddr`, `subprocess.call`, test namespace with `eth0`.
- Integration role: end-to-end validation that packet rewrites occur bidirectionally and map counters increase.
- Risks: invasive network setup; depends on wrapper-created namespace and IP topology. No explicit teardown in this file.
- Study notes: good example of wiring a BPF TC action via pyroute2 from Python.

## `sources/bcc/tests/python/utils.py`
- Purpose: shared test helpers for environment detection, optional-failure annotation, binary presence checks, namespace subprocess wrapper, and kernel version gating.
- Important symbols/configuration: `mayFail`, `skipUnlessHasBinaries`, `NSPopenWithCheck`, `kernel_version_ge()`, `has_executable()`.
- Dependencies: `pyroute2.NSPopen`, `traceback`, `shutil`, `logging`, `os`, `re`.
- Integration role: central support module used across the Python test suite for skips and soft-fail behavior.
- Risks: `mayFail` logs an expected failure but then re-raises, so its effect depends on unittest behavior around the wrapper; it is not a transparent suppressor. `kernel_version_ge` parses only major/minor from `os.uname()[2]`.
- Study notes: read this before interpreting `@mayFail` and `@skipUnless(kernel_version_ge(...))` in the tests.

## `sources/bcc/tests/wrapper.sh.in`
- Purpose: CMake-templated shell wrapper that runs tests in either a plain process, with `sudo`, or inside a dedicated network namespace.
- Important symbols/configuration: templated `PYTHONPATH` and `LD_LIBRARY_PATH`; `ns_run`, `sudo_run`, `simple_run`; namespace setup creates a veth pair and configures `eth0`/`172.16.1.2`.
- Dependencies: `sudo`, `ip`, `ethtool`, environment variables from the build tree.
- Integration role: provides the infrastructure required by networked tests such as `test_stat1.py` and `test_xlate1.py`.
- Risks: requires privilege; cleanup relies on shell traps. Namespace interface/IP assumptions are hardcoded.
- Study notes: this script explains why many tests assume an `eth0` device and `172.16.1.x` peer.

## `sources/bcc/tools/CMakeLists.txt`
- Purpose: installs BCC tools and supporting docs/scripts.
- Important symbols/configuration: `file(GLOB ...)` over `*.c`, `*.py`, `*.sh`, `*.txt`; Python tools installed without `.py` suffix; most shell scripts are postprocessed to remove `.py -l` fragments before install.
- Dependencies: CMake install rules, subdirectories `lib` and `old`.
- Integration role: packaging layer that shapes the installed CLI surface tested by `test_tools_smoke.py`.
- Risks: broad `GLOB` usage can hide accidental file additions/removals. The shell-script content rewrite is string-based and fragile.
- Study notes: important for understanding why installed tool names differ from source filenames.

## `sources/bcc/tools/argdist.py`
- Purpose: configurable tracing tool that builds BPF programs to histogram or frequency-count function arguments, return values, entry arguments, latency, tracepoint fields, and USDT args.
- Important symbols/configuration: `Probe` class parses specifiers like `p:c:write(int fd):int:fd`; supports aliases `$PID`, `$COMM`, `$retval`, `$entry(...)`, `$latency`; `Tool` aggregates probes and generates one BPF source blob.
- Dependencies: `bcc.BPF`, `USDT`, `StrcmpRewrite`, `argparse`, `re`, `traceback`.
- Integration role: one of the most dynamic tools in the tree; it is effectively a DSL compiler from CLI specifiers to BPF C plus attachment logic.
- Risks: string-templated codegen is complex and fragile. Entry/return probe coordination, string handling, and USDT arg typing are all easy breakpoints. Feature behavior depends on kernel batch-map support and available symbols.
- Study notes: the key design is two-phase rewriting: parse/alias substitution, then optional entry-probe generation when exit probes reference entry-time state.

## `sources/bcc/tools/bashreadline.py`
- Purpose: prints commands entered into interactive bash shells by uretprobing `readline`.
- Important symbols/configuration: `get_sym()` prefers `readline_internal_teardown` if present, else `readline`; BPF program reads the returned user string and filters `comm == "bash"`.
- Dependencies: `pyelftools.ELFFile`, `bcc.BPF`, `argparse`, perf buffers.
- Integration role: simple user-space tracing tool demonstrating uretprobe string capture and symbol fallback logic.
- Risks: symbol selection is heuristic and library-path dependent; default fallback between `/bin/bash` and a supplied shared library can be confusing.
- Study notes: compact example of `bpf_probe_read_user()` against `PT_REGS_RC(ctx)`.

## `sources/bcc/tools/bindsnoop.py`
- Purpose: traces IPv4/IPv6 `bind()` calls and reports address, port, protocol, relevant socket options, interface binding, and optionally aggregates counts.
- Important symbols/configuration: BPF maps `currsock`, `ipv4/ipv6_count`; entry/return split stores `struct socket *` by TID; `union bind_options` decodes `freebind`, `transparent`, `bind_address_no_port`, `reuseaddr`, `reuseport`; container filters are injected by `filter_by_containers(args)`.
- Dependencies: `bcc.BPF`, `bcc.containers`, `bcc.utils.printb`, socket constants, `inet_ntop`, kernel `inet_bind` / `inet6_bind`.
- Integration role: production-grade tool with both trace and count modes, dynamic source substitution for filters, and kernel-structure field decoding.
- Risks: reads several kernel bitfields via layout-dependent pointer arithmetic; kernel struct drift is the main hazard. Count and trace paths share one source template, increasing complexity.
- Study notes: a strong example of how BCC tools work around inaccessible bitfields and cross-version struct differences.

## `sources/bcc/tools/biolatency.py`
- Purpose: summarizes block I/O latency as a histogram, optionally per disk, per flags, with queued-time mode and extension stats.
- Important symbols/configuration: `start` hash keyed by `{dev, sector, [flags]}`; histogram `dist`; optional `extension` array storing total/count; dynamic selection of kprobes vs tracepoints and request field names (`rq_disk` vs `q->disk`).
- Dependencies: `bcc.BPF`, `argparse`, `/proc/diskstats`, block-layer probes/tracepoints.
- Integration role: classic BCC tool with adaptive kernel compatibility logic and multiple output formats including JSON.
- Risks: correlation by `{dev, sector}` can collide for reused sectors; start/done attachment choices vary by kernel and queued-mode flag. The tool disables `-F` when forced onto tracepoints because required flags are unavailable.
- Study notes: good reference for cross-kernel attach fallback strategy and dynamic BPF source patching.

## `sources/bcc/tools/biolatpcts.py`
- Purpose: monitors block-device latency percentiles using three percpu arrays with different bucket granularities.
- Important symbols/configuration: raw tracepoint `block_rq_complete`; arrays `rwdf_100ms`, `rwdf_1ms`, `rwdf_10us`; `calc_lat_pct()` reconstructs percentiles from hierarchical buckets; `--which` chooses `alloc_time_ns`, `start_time_ns`, or `io_start_time_ns`.
- Dependencies: `bcc.BPF`, `threading.Event`, `signal`, `os.stat` for device resolution.
- Integration role: higher-level percentile tool built on custom histogram math rather than `BPF_HISTOGRAM`.
- Risks: relies on request timestamp fields existing on the running kernel. Percentile reconstruction is approximate by bucket midpoint, not exact.
- Study notes: notable for its signal-driven reporting model: `SIGUSR1/2` can trigger snapshots without or with counter reset.

## `sources/bcc/tools/biopattern.py`
- Purpose: reports sequential vs random block I/O completion patterns per device.
- Important symbols/configuration: `counters` hash storing `last_sector`, `bytes`, `sequential`, `random`; `TRACEPOINT_PROBE(block, block_rq_complete)`; optional single-disk filter.
- Dependencies: `bcc.BPF`, `/proc/partitions`, `os.stat`.
- Integration role: lightweight tracepoint-based analytics tool; uses hash batch lookup/delete when available.
- Risks: “sequential” means `last_sector == current sector`, so it treats exact continuation only; missed events or merged requests distort ratios. One hash entry per device means concurrent streams on the same disk are conflated.
- Study notes: simple but good example of incremental state kept entirely in a hash map.

## `sources/bcc/tools/biosnoop.lua`
- Purpose: Lua implementation of a block I/O snooping tool, tracing request start/completion and printing per-I/O latency records.
- Important symbols/configuration: BPF maps `start` and `infobyreq`; perf output `events`; Lua-side `print_event()` decodes `rwflag`, timestamps, sector, bytes, disk name, and comm.
- Dependencies: `bcc-lua`, Lua `ffi`, block-layer kprobes.
- Integration role: shows that the BCC ecosystem exposes similar tracing capabilities through Lua, not just Python.
- Risks: hardcodes `req->rq_disk`; compared with newer Python tools, compatibility handling is limited. The timestamp delta accumulation in Lua is somewhat ad hoc.
- Study notes: useful if researching non-Python frontends; the embedded C follows the classic BCC request-correlation pattern.
