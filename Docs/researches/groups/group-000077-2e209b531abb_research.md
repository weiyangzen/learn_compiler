## `sources/bcc/tests/cc/debuginfo_test_lib.cc`
- Purpose: tiny shared-library fixture for debuginfo/symbol-resolution tests.
- Important symbol: `extern "C" int symbol()` exports an unmangled symbol name, making lookup deterministic across C/C++ boundaries.
- Integration role: likely compiled into `libdebuginfo_test_lib.so` and consumed by zip/debuginfo resolution tests.
- Risk/study note: intentionally minimal; any ABI change here would directly affect symbol-name-based tests.

## `sources/bcc/tests/cc/test_array_table.cc`
- Purpose: exercises C++ `BPFArrayTable` and `BPFPercpuArrayTable` wrappers over BCC-defined `array` maps.
- Important symbols/config: inline BPF sources use `BPF_TABLE("array", ...)`, `BPF_PERCPU_ARRAY(...)`; tests cover `update_value`, `get_value`, `get_table_offline`, type mismatch throws, and `BPFTable::get_possible_cpu_count()`.
- Dependencies: `BPF.h`, Catch2, `<linux/version.h>`; percpu coverage is gated on kernel `>= 4.6.0`.
- Integration role: validates typed host-side map APIs and map-kind dispatch from `bpf.get_*_table(...)`.
- Risks/study notes: relies on out-of-range index failure semantics; one constructor explicitly disables the rw engine, so behavior differs from tests that depend on string formatting/parsing support.

## `sources/bcc/tests/cc/test_bpf_table.cc`
- Purpose: broader C++ table API coverage, including stringly-typed `BPFTable`, typed hash tables, stack trace tables, and build-id stack tables.
- Important symbols/config: `ebpf::bpf_module_rw_engine_enabled()` controls test tagging; tests use `get_table`, `update_value/get_value/remove_value`, `clear_table_non_atomic`, `attach_kprobe`, `get_stack_table`, `get_stackbuildid_table`, `add_module`.
- Dependencies: syscall probing via `getuid`, kernel guards for percpu (`>=4.6`) and build-id stack traces (`>=4.17`).
- Integration role: checks table lifetime behavior after `BPF` destruction, stack-symbol resolution, and module registration for user-space symbolization.
- Risks/study notes: symbol matching uses substring checks (`sys_getuid`, `getuid`) and distro-specific libc paths; stack-table tests are environment-sensitive and privileged.

## `sources/bcc/tests/cc/test_c_api.cc`
- Purpose: large integration suite for the C API around process/module discovery, symbol resolution, debuginfo lookup, perf maps, `/proc/maps` parsing, namespace handling, and CPU enumeration.
- Important symbols/config: uses `bcc_procutils_*`, `bcc_resolve_symname`, `bcc_symcache_*`, `bcc_elf_get_buildid`, `_procfs_maps_each_module`, `_bcc_syms_find_module`, `__so_calc_global_addr`, `__so_calc_mod_offset`; `lazy_opt` enables lazy symbolization/debug-file lookup.
- Dependencies: ELF/dlopen APIs, mount/pid namespaces via `clone`, temporary files/dirs, Catch2, helper `cmd_scanf`, test archives and shared objects in `CMAKE_CURRENT_BINARY_DIR`.
- Integration role: this is the main ABI-facing regression suite for libbcc symbol/debuginfo behavior across host, child process, namespace, zip-archive, build-id, and perf-map cases.
- Risks/study notes: high environmental sensitivity (root-only kernel symbol iteration, namespace support, external tools like `nm`, `readelf`, `pgrep` semantics, timing via `sleep`); many tests assert behavior after process exit, so cache semantics matter.

## `sources/bcc/tests/cc/test_cg_storage.cc`
- Purpose: validates cgroup-local storage and percpu cgroup-local storage map wrappers can load and that unattached maps reject direct host-side access.
- Important symbols/config: inline BPF uses `BPF_CGROUP_STORAGE` / `BPF_PERCPU_CGROUP_STORAGE`; host uses `get_cg_storage_table` and `get_percpu_cg_storage_table`.
- Dependencies: kernel guards `>=4.19` and `>=4.20`, `BPF.h`, Catch2.
- Integration role: checks map declaration support and expected runtime model: storage exists only after program attachment to a cgroup hook.
- Risks/study notes: negative-path-focused; it does not verify successful storage access under real attachment.

## `sources/bcc/tests/cc/test_hash_table.cc`
- Purpose: typed C++ coverage for hash and percpu-hash maps.
- Important symbols/config: uses `BPF_TABLE("hash", ...)`, `BPF_PERCPU_HASH`, `get_hash_table`, `get_percpu_hash_table`, `update_value`, `remove_value`, `get_table_offline`, `clear_table_non_atomic`.
- Dependencies: `BPF.h`, Catch2, kernel `>=4.6` for percpu tests.
- Integration role: validates typed key/value marshalling, type mismatch detection, full-table walking, and percpu vector layout.
- Risks/study notes: assumes returned offline entries preserve enough structure for direct assertions; order is not semantically important except where indexed by loop assumptions.

## `sources/bcc/tests/cc/test_libbcc.cc`
- Purpose: Catch2 test runner definition for the C++ test binary.
- Important symbols/config: `#define CATCH_CONFIG_MAIN`.
- Integration role: supplies `main()` once for the cc test executable.
- Risk/study note: no test logic here; build composition matters because only one TU should define `CATCH_CONFIG_MAIN`.

## `sources/bcc/tests/cc/test_map_in_map.cc`
- Purpose: validates map-in-map features for hash-of-maps and array-of-maps, including custom key types and inner-map compatibility checks.
- Important symbols/config: BPF macros `BPF_HASH_OF_MAPS`, `BPF_ARRAY_OF_MAPS`; host API `get_map_in_map_table`, inner-map `get_fd()`, live validation via `attach_kprobe(getuid)`.
- Dependencies: kernel `>=4.11`, `BPF.h`, Catch2, syscall probing.
- Integration role: checks that host-side outer-map updates enforce inner-map type compatibility and that eBPF programs can dereference returned inner maps and mutate them.
- Risks/study notes: compatibility failures are asserted with `res.code() == -1`, so exact status-code contract matters; behavior depends on kernel support for map-in-map and kprobe attach privileges.

## `sources/bcc/tests/cc/test_parse_tracepoint.cc`
- Purpose: unit-tests the tracepoint format parser that converts tracefs field descriptions into C struct definitions.
- Important symbols/config: `ebpf::parse_tracepoint(input, category, event)`; expected output includes synthetic padding fields like `__pad_*` and `__do_not_use__*`.
- Dependencies: `BPF.h`, Catch2, `common.h`, stringstream input fixtures.
- Integration role: validates code generation for tracepoint argument structs, especially offset handling, ignored common fields, and padding insertion.
- Risks/study notes: assertions are exact string matches, so formatting and field-order stability are part of the API surface.

## `sources/bcc/tests/cc/test_perf_event.cc`
- Purpose: tests both reading from a `BPF_PERF_ARRAY` and attaching eBPF programs to perf events.
- Important symbols/config: inline BPF uses `BPF_PERF_ARRAY`, `perf_read`, `perf_counter_value`, `bpf_perf_prog_read_value`; host uses `open_perf_event`, `close_perf_event`, `attach_perf_event`, `detach_perf_event`.
- Dependencies: kernel guards `>=4.13`, `>=4.15`, perf event types from `<linux/perf_event.h>`, `getuid`, `sleep`.
- Integration role: validates perf-event plumbing in both directions: eBPF reading from configured perf counters and perf infrastructure invoking eBPF programs.
- Risks/study notes: counter values are timing-sensitive; comments already document conservative thresholds to reduce flakiness.

## `sources/bcc/tests/cc/test_pinned_table.cc`
- Purpose: exercises pinned-map support through bpffs for normal hash maps and socket storage maps.
- Important symbols/config: uses `BPF_TABLE_PINNED(...)`, `bpf_obj_pin(...)`, manual `/sys/fs/bpf` mount management, and `BPF_F_NO_PREALLOC`.
- Dependencies: kernel guards `>=4.12` and `>=5.2`, privileged mount/unmount operations, `BPF.h`, Catch2.
- Integration role: validates that pinned maps can be reopened by later BPF programs and that pinned `sk_storage` maps expose helper methods such as `.sk_storage_get()`.
- Risks/study notes: mutates global bpffs state and assumes no conflicting mount/path ownership; cleanup is manual and failure-prone if interrupted.

## `sources/bcc/tests/cc/test_prog_table.cc`
- Purpose: tests `prog` map support for storing program FDs.
- Important symbols/config: `BPF_TABLE("prog", int, int, myprog, 16)`, `get_prog_table`, separate BPF program compiled and loaded via `load_func("hello", BPF_PROG_TYPE_SCHED_CLS, fd)`.
- Dependencies: `BPF.h`, Catch2.
- Integration role: validates host-side insertion/removal of program FDs and bounds checking on program-array-like tables.
- Risks/study notes: only host-side operations are tested; no tail-call execution path is exercised here.

## `sources/bcc/tests/cc/test_queuestack_table.cc`
- Purpose: validates queue/stack map wrappers exposed as `BPFQueueStackTable`.
- Important symbols/config: inline macros `BPF_QUEUE` and `BPF_STACK`; host uses `push_value`, `pop_value`, `get_head`.
- Dependencies: kernel `>=4.20`, `BPF.h`, Catch2.
- Integration role: checks FIFO behavior for queue maps and LIFO behavior for stack maps through the same wrapper type.
- Risks/study notes: tests only fixed-capacity fill/drain behavior; overflow paths are not covered.

## `sources/bcc/tests/cc/test_shared_table.cc`
- Purpose: verifies BCC “shared table” namespacing semantics across multiple `ebpf::BPF` instances.
- Important symbols/config: `BPF_TABLE_SHARED("array", ...)` vs `BPF_TABLE("extern", ...)`; constructors pass namespace strings `"ns1"` / `"ns2"` and disable rw engine.
- Dependencies: `BPF.h`, Catch2.
- Integration role: demonstrates that programs in the same logical namespace share a backing map, while different namespaces remain isolated.
- Risks/study notes: namespace concept is BCC-internal, not Linux namespaces; correctness depends on how the library keys shared-map registries.

## `sources/bcc/tests/cc/test_sk_storage.cc`
- Purpose: tests host-side access to `BPF_SK_STORAGE` maps keyed by socket FD.
- Important symbols/config: BPF program calls `sk_storage_get(..., BPF_SK_STORAGE_GET_F_CREATE)`; host uses `get_sk_storage_table<unsigned long long>()`, `get_value`, `update_value`, `remove_value`.
- Dependencies: kernel `>=5.2`, UDP socket creation, `BPF_PROG_TYPE_CGROUP_SKB`.
- Integration role: validates `sk_storage` declaration support, program-load compatibility, and CRUD semantics from userspace.
- Risks/study notes: the loaded program is not attached, so program-side increment path is not exercised; only map API semantics are.

## `sources/bcc/tests/cc/test_sock_table.cc`
- Purpose: covers `BPF_SOCKMAP` and `BPF_SOCKHASH` declarations and minimal userspace update/remove semantics.
- Important symbols/config: expected update result depends on kernel version (`<5.15` vs `>=5.15`) because pre-5.15 kernels required established TCP sockets for updates; tests use UDP sockets intentionally.
- Dependencies: kernel `>=4.18`, socket APIs, `BPF.h`, Catch2.
- Integration role: verifies map declarations, helper method availability in inline BPF (`sock_map_update`, `sock_hash_update`, redirect helpers), and host-side update behavior against kernel rules.
- Risks/study notes: behavior is kernel-version-specific and protocol-specific; success/failure here is not purely library-driven.

## `sources/bcc/tests/cc/test_static.c`
- Purpose: tiny C-only smoke test for static linking / pure C API entrypoints.
- Important symbols/config: calls `bpf_module_create_c_from_string(...)` with a trivial array-map definition.
- Dependencies: `bcc_common.h`.
- Integration role: verifies that C consumers can instantiate a module without C++ wrappers.
- Risks/study note: only checks non-null module creation; no cleanup or deeper functionality is exercised.

## `sources/bcc/tests/cc/test_usdt_args.cc`
- Purpose: architecture-specific parser tests for USDT argument syntax.
- Important symbols/config: overloaded `verify_register(...)` helpers inspect parsed `USDT::Argument` fields such as `constant`, `base_register_name`, `deref_offset`, `deref_ident`, `index_register_name`, and `scale`.
- Dependencies: `usdt.h`, Catch2, `std::experimental::optional`; code paths vary across `aarch64`, `loongarch64`, `powerpc64`, `s390x`, `riscv`, `x86_64`.
- Integration role: regression suite for assembly-operand parsing used when materializing probe arguments into BPF-accessible form.
- Risks/study notes: coverage is architecture-fragmented; unsupported architectures compile out entirely, so portability depends on parser parity elsewhere.

## `sources/bcc/tests/cc/test_usdt_probes.cc`
- Purpose: end-to-end USDT discovery and attachment tests against the test binary itself, a shared library, and optional Ruby runtimes.
- Important symbols/config: uses `FOLLY_SDT`, `FOLLY_SDT_WITH_SEMAPHORE`, `USDT::Context`, C++ `ebpf::USDT`, `attach_usdt`, `attach_usdt_all`, `set_probe_matching_kludge`, and child-process helpers.
- Dependencies: `api/BPF.h`, `usdt.h`, Folly static tracepoint headers, syscall/process APIs, optional Ruby/unshare/readelf tooling, kernel `>=4.20` for semaphore activation test.
- Integration role: validates probe enumeration, metadata (`provider`, `num_locations`, `num_arguments`, `need_enable`), partial-init failure recovery, namespace-aware attachment, and semaphore refcount behavior.
- Risks/study notes: highly environment-dependent; Ruby tests are soft-fail style, and namespace tests require host support plus overlayfs/path quirks.

## `sources/bcc/tests/cc/test_zip.cc`
- Purpose: tests zip archive support used by debuginfo/module resolution.
- Important symbols/config: `bcc_zip_archive_open`, `bcc_zip_archive_find_entry`, `bcc_zip_archive_find_entry_at_offset`, `bcc_zip_archive_open_and_find`; helpers validate entry names and uncompressed contents.
- Dependencies: `bcc_zip.h`, Catch2, archive fixtures in `CMAKE_CURRENT_BINARY_DIR`.
- Integration role: confirms both name-based and offset-based lookup, plus `archive.zip!/path` compound-path handling.
- Risks/study notes: assertions assume stored entries are uncompressed (`compression == 0`); compressed-entry behavior is not covered.

## `sources/bcc/tests/cc/usdt_test_lib.cc`
- Purpose: shared-library USDT fixture used by probe-discovery tests.
- Important symbols/config: `extern "C" int lib_probed_function()` emits `FOLLY_SDT(libbcc_test, sample_lib_probe_1, an_int)`.
- Dependencies: Folly tracepoint macros, `getpid`.
- Integration role: gives USDT tests a probe that lives in a shared object rather than the main executable.
- Risks/study note: probe name/provider are hard-coded into multiple tests, so renaming breaks discovery expectations.

## `sources/bcc/tests/cc/utils.cc`
- Purpose: simple shell-command helper used by tests to scrape tool output.
- Important symbols/config: `int cmd_scanf(const char *cmd, const char *fmt, ...)` wraps `popen`, `vfscanf`, `pclose`.
- Dependencies: stdio/varargs.
- Integration role: supports readelf/nm/pgrep-driven assertions in USDT and symbol tests.
- Risks/study notes: no robust error checking on `vfscanf` result; shell-based parsing makes tests dependent on host tool output stability.

## `sources/bcc/tests/lua/CMakeLists.txt`
- Purpose: registers Lua test targets conditionally.
- Important symbols/config: `find_program(LUAJIT ...)`, `find_program(BUSTED ...)`, `RUN_LUA_TESTS`, `TEST_WRAPPER`; most tests run with `sudo`, `test_standalone.sh` runs from `${CMAKE_BINARY_DIR}`.
- Integration role: defines the Lua test matrix and module search paths for busted.
- Risks/study notes: heavy runtime dependencies and privilege requirements; tests silently disappear when `RUN_LUA_TESTS`/`LUAJIT` are absent.

## `sources/bcc/tests/lua/luaunit.lua`
- Purpose: vendored LuaUnit 3.2 test framework used by Lua tests.
- Important symbols/config: rich assertion library, sorted table comparison, CLI parsing, text/TAP/JUnit outputters, `LuaUnit.run()`, `NodeStatus`, optional global assert export.
- Dependencies: standard Lua libs only.
- Integration role: provides the test harness semantics for all local Lua suites, including discovery (`test*` naming), filtering, and reporting.
- Risks/study notes: this is third-party infrastructure, not BCC logic; changes here affect all Lua tests’ assertion and output behavior.

## `sources/bcc/tests/lua/test_clang.lua`
- Purpose: broad Lua binding smoke suite for compiling BPF text, loading functions, map formatting/parsing, exported maps, and error propagation.
- Important symbols/config: `BPF:new{text=..., debug=..., cflags=...}`, `load_func`, `load_funcs`, table `key_sprintf/leaf_sprintf/leaf_scanf`, `BPF_TABLE_PUBLIC`, syntax-error assertion.
- Dependencies: `test_helper`, Lua `ffi` in some cases, BCC Lua bindings.
- Integration role: validates that the Lua frontend can express common BPF patterns and invoke the same compiler/runtime surfaces as the C++/Python APIs.
- Risks/study notes: mostly compile/load tests, so runtime behavior is lightly covered; many cases depend on kernel headers being available to Clang.

## `sources/bcc/tests/lua/test_dump.lua`
- Purpose: verifies Lua binding access to compiled instruction bytes.
- Important symbols/config: `b:dump_func("entry")` must equal a fixed raw instruction sequence for `return 1`.
- Dependencies: `test_helper`.
- Integration role: ensures function dumping is exposed and deterministic for a trivial program.
- Risks/study notes: very ABI-sensitive; backend codegen changes could invalidate the exact byte-string expectation.

## `sources/bcc/tests/lua/test_helper.lua`
- Purpose: shared Lua test bootstrap.
- Important symbols/config: rewrites `package.path`, enables global LuaUnit assertions, binds `BCC`/`BPF`, disables `log.enabled`, and returns a `suite(name, f)` helper that registers the suite then `os.exit(LuaUnit.run())`.
- Dependencies: `debug`, `luaunit`, `bcc.init`.
- Integration role: centralizes path setup and test-launch convention for all Lua suites.
- Risks/study notes: immediate `os.exit()` means each file is expected to be a standalone test entry.

## `sources/bcc/tests/lua/test_standalone.sh`
- Purpose: shell smoke test for the standalone `bcc-lua` executable.
- Important symbols/config: requires built `src/lua/bcc-lua`, checks `ldd` for `luajit`, runs `examples/lua/offcputime.lua` via `sudo`.
- Dependencies: bash, `ldd`, `sudo`, example probe script, built binary.
- Integration role: verifies executable packaging and dynamic linkage, not just Lua module importability.
- Risks/study notes: environment-heavy and destructive to cwd-local `probe.lua` / `libbcc.so`; skips rather than fails if `bcc-lua` is absent.

## `sources/bcc/tests/lua/test_uprobes.lua`
- Purpose: Lua binding tests for uprobe and uretprobe attachment to shared libraries and binaries.
- Important symbols/config: `attach_uprobe{name=..., sym=..., fn_name=..., pid=..., retprobe=...}`, `BPF.num_open_uprobes()`, map `stats`.
- Dependencies: Lua `ffi`, libc `malloc_stats`, `/usr/bin/python3`, `test_helper`.
- Integration role: validates symbol-based attachment, per-PID filtering, and cleanup through `BPF.cleanup()` in teardown.
- Risks/study notes: binary-path and symbol assumptions are host-specific; Python `_start` availability may vary with packaging.

## `sources/bcc/tests/python/CMakeLists.txt`
- Purpose: defines the Python test matrix and probes for optional external binaries.
- Important symbols/config: `find_program` for `arping`, `netperf`, `iperf/iperf3`; many `add_test(...)` entries invoke `${TEST_WRAPPER}` with modes like `sudo`, `namespace`, or `simple`.
- Integration role: the central orchestration layer for Python integration tests.
- Risks/study notes: tests are numerous, privilege-heavy, and partly architecture-gated (`usdt` skipped on ppc64/ppc64le).

## `sources/bcc/tests/python/dummy.cc`
- Purpose: simple long-lived process fixture for Python-side symbol/uprobe-style tests.
- Important symbols/config: `some_namespace::some_function` is `static` and `noinline`; `main()` prints its address and result, then sleeps.
- Dependencies: stdio, `sleep`.
- Integration role: supplies a predictable process with a known function symbol/address for external inspection.
- Risks/study notes: internal linkage plus name mangling may matter for symbol-resolution expectations; printed address is runtime-specific.

## `sources/bcc/tests/python/include/folly/tracing/StaticTracepoint-ELF.h`
- Purpose: ELF-specific implementation macros for Folly static tracepoints used in USDT fixtures.
- Important symbols/config: architecture-specific `FOLLY_SDT_NOP`, `.note.stapsdt` layout, semaphore section `.probes`, variadic operand templates, `FOLLY_SDT_DEFINE_SEMAPHORE`.
- Dependencies: GCC/Clang inline assembly and ELF targets on x86/aarch64/arm.
- Integration role: emits the actual note metadata that BCC USDT discovery reads.
- Risks/study notes: tightly ABI/toolchain coupled; unsupported architectures hard-error here.

## `sources/bcc/tests/python/include/folly/tracing/StaticTracepoint.h`
- Purpose: public wrapper selecting ELF static-tracepoint support or no-op fallbacks.
- Important symbols/config: `FOLLY_SDT`, `FOLLY_SDT_WITH_SEMAPHORE`, `FOLLY_SDT_IS_ENABLED`, `FOLLY_DISABLE_SDT`.
- Dependencies: platform macros and the ELF implementation header.
- Integration role: the stable macro surface used by the C++ test fixtures.
- Risks/study notes: probe generation silently compiles away on unsupported platforms, which can change test meaning.

## `sources/bcc/tests/python/simulation.py`
- Purpose: namespace/network-topology helper for Python networking tests.
- Important symbols/config: `Simulation` manages `IPDB`, `NetNS`, `NSPopen`, veth creation, tc ingress BPF filters, IPv6 disabling, route setup, and cleanup via `release()`.
- Dependencies: `pyroute2`, `subprocess`, Linux namespaces/networking.
- Integration role: reusable infra for complex end-to-end packet-path tests such as bridge/router simulations.
- Risks/study notes: stateful and side-effect-heavy; cleanup robustness matters because leaked namespaces/interfaces can poison later tests.

## `sources/bcc/tests/python/test_array.py`
- Purpose: Python binding tests for array maps and perf buffers.
- Important symbols/config: uses `BPF_ARRAY`, `BPF_PERF_OUTPUT`, Python table indexing with ctypes/native ints, `open_perf_buffer`, `perf_buffer_poll`, `get_online_cpus`.
- Dependencies: `bcc.BPF`, `ctypes`, `subprocess`, `taskset`, sleep syscalls in probed commands.
- Integration role: validates Pythonic map access, negative indexing semantics for arrays, and per-CPU perf-buffer event delivery.
- Risks/study notes: perf-buffer tests are timing-sensitive and depend on syscall naming/availability (`nanosleep`, `clock_nanosleep`).

## `sources/bcc/tests/python/test_attach_perf_event.py`
- Purpose: tests Python raw perf-event attachment API.
- Important symbols/config: builds `Perf.perf_event_attr`, uses enums `PerfType`, `PerfHWConfig`, `PerfSWConfig`, `PerfEventSampleFormat`, and attaches with `attach_perf_event_raw`.
- Dependencies: kernel-version decorators, helper decorators `mayFail`, hardware/software perf support.
- Integration role: validates that Python can configure raw perf attributes, including `sample_type=ADDR` and `precise_ip` for x86.
- Risks/study notes: hardware-event tests are explicitly flaky in CI/VMs; these are closer to environment validation than pure library regression tests.

## `sources/bcc/tests/python/test_bpf_log.py`
- Purpose: checks verifier-log emission behavior when loading an invalid BPF program.
- Important symbols/config: constructs a deliberately invalid program through repeated null-checked lookups ending in unchecked dereference; stderr is redirected to a temp file.
- Dependencies: `BPF(debug=2|0)`, `tempfile`, `os.dup2`.
- Integration role: ensures relevant verifier text (`"R0 invalid mem access 'map_value_or_null'"`) reaches stderr regardless of debug mode when load fails.
- Risks/study notes: exact verifier wording is kernel-dependent; the test assumes a stable error substring.

## `sources/bcc/tests/python/test_brb.c`
- Purpose: eBPF data-plane program implementing a custom bridge/router topology with tail calls and several coordination maps.
- Important symbols/config: `BPF_PROG_ARRAY(jump)`, multiple `BPF_ARRAY`/`BPF_HASH` maps for PEM and two bridges; entry programs `pem`, `br1`, `br2`; packet metadata is passed through `skb->cb`/`tc_index`.
- Dependencies: `bcc/proto.h` parsing helpers and tc `__sk_buff` context.
- Integration role: paired with `test_brb.py` to validate multi-program packet forwarding, MAC learning, router redirection, and stats accounting.
- Risks/study notes: uses implicit packet parsing assumptions and mutable `skb` metadata; correctness depends on tc ingress placement and stable custom conventions in `cb[]`.

## `sources/bcc/tests/python/test_brb.py`
- Purpose: end-to-end topology test for `test_brb.c`.
- Important symbols/config: builds namespaces via `Simulation`, loads `pem/br1/br2`, populates jump and forwarding tables, then validates `arping`, `ping`, `iperf`, and `netperf`.
- Dependencies: `pyroute2`, `bcc.BPF`, external binaries, root/network namespace support.
- Integration role: proves the control plane in Python and the forwarding plane in BPF interoperate correctly.
- Risks/study notes: very environment-sensitive and long-running; failures can stem from network tooling, namespace cleanup, kernel tc behavior, or BPF logic.

## `sources/bcc/tests/python/test_brb2.c`
- Purpose: simpler PEM-only forwarding eBPF program for a topology that uses Linux bridges instead of BPF bridge logic.
- Important symbols/config: `BPF_HASH(pem_dest, u32, u32, 256)`, `BPF_ARRAY(pem_stats, u32, 1)`, entry `pem` uses `ingress_ifindex` and `bpf_clone_redirect`.
- Dependencies: `bcc/proto.h`.
- Integration role: paired with `test_brb2.py` to isolate PEM forwarding while delegating bridging to the kernel.
- Risks/study notes: packet accounting only covers IPv4/ARP; other ethertypes are ignored.

## `sources/bcc/tests/python/test_brb2.py`
- Purpose: topology/integration test for `test_brb2.c` using real Linux bridge devices.
- Important symbols/config: dynamically allocates interface names, creates bridges/veth pairs, attaches tc-BPF filters, populates `pem_dest`, and runs connectivity/performance tools.
- Dependencies: `pyroute2`, `subprocess`, `Simulation`, external binaries, `mayFail`.
- Integration role: validates a mixed kernel-bridge/BPF-forwarder deployment model.
- Risks/study notes: marked may-fail in CI; resource cleanup is complex and partial leaks are plausible on interruptions.

## `sources/bcc/tests/python/test_call1.c`
- Purpose: small tail-call parser demo for tc packets.
- Important symbols/config: `BPF_PROG_ARRAY(jump, 64)`, `BPF_ARRAY(stats, u64, 64)`, enum states, entry programs `parse_ether`, `parse_arp`, `parse_ip`, `eop`; uses `bpf_dext_pkt` and `jump.call`.
- Dependencies: tc `__sk_buff`.
- Integration role: paired with Python setup that loads each stage and populates the program array.
- Risks/study notes: no `break` after switch cases in `parse_ether`; intended tail-call fallthrough behavior depends on `jump.call` not returning when successful.

## `sources/bcc/tests/python/test_call1.py`
- Purpose: userspace harness for `test_call1.c`.
- Important symbols/config: loads each parser as `BPF.SCHED_CLS`, attaches `parse_ether` as tc filter on `eth0`, fills the `jump` program array, and checks `stats` after sending a UDP packet.
- Dependencies: `bcc.BPF`, `pyroute2.IPRoute`, sockets, `mayFail`.
- Integration role: validates program-array population and tail-call dispatch from Python.
- Risks/study notes: assumes an `eth0` interface and reachable ARP/IP activity; the test may fail in constrained CI due to packet loss or interface naming.
