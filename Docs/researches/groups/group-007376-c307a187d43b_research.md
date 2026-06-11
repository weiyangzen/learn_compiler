## `sources/lttng-ust/src/lib/lttng-ust/perf_event.h`
Purpose: vendored Linux perf UAPI header copied from kernel v4.7, exposing perf event enums, structs, ioctls, mmap page layout, record formats, and sampling metadata. Important symbols: `perf_event_attr`, `perf_event_mmap_page`, `perf_event_type`, `perf_branch_entry`, `PERF_EVENT_IOC_*`; deps are kernel-style headers (`linux/types.h`, `linux/ioctl.h`, `asm/byteorder.h`). Integration role: local ABI definition for code that needs perf-compatible structure/layout without relying on host headers; risk/study note: this is a frozen kernel snapshot, so compatibility depends on consumers tolerating missing newer perf ABI fields.

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash-internal.h`
Purpose: internal definitions for the lock-free RCU hash table implementation, especially opaque table state and debug/allocation helpers. Important symbols: `struct lttng_ust_lfht`, `dbg_printf`, `MAX_TABLE_ORDER`, `MAX_CHUNK_TABLE`, `poison_free`, `__default_alloc_lttng_ust_lfht`; deps: public `rculfhash.h`, pthreads, `common/utils.h`. Integration role: shared private contract between `rculfhash.c` and memory-management backends; risk/study note: fast-path fields are tightly layout-sensitive, and `assert()`-based allocation handling means OOM aborts in debug/assert-enabled builds.

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash-mm-chunk.c`
Purpose: chunk-backed bucket allocator for the RCU LF hash table. Important symbols: `lttng_ust_lfht_alloc_bucket_table`, `lttng_ust_lfht_free_bucket_table`, `bucket_at`, `alloc_lttng_ust_lfht`, exported backend `lttng_ust_lfht_mm_chunk`; deps: `rculfhash-internal.h`. Integration role: one selectable `lttng_ust_lfht_mm_type` backend trading large contiguous tables for fixed-size chunk arrays; risk/study note: sizing depends on `min_nr_alloc_buckets` and `MAX_CHUNK_TABLE`, so mis-sizing increases pointer table footprint or chunk count.

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash-mm-mmap.c`
Purpose: mmap/reservation-based bucket allocator that reserves a large address range and populates/discards subranges lazily. Important symbols: `memory_map`, `memory_populate`, `memory_discard`, backend `lttng_ust_lfht_mm_mmap`; deps: `mmap`, `mprotect`, `munmap`, `getpagesize`, `rculfhash-internal.h`. Integration role: preferred 64-bit backend for bounded table sizes because bucket lookup is direct and allocation can stay sparse; risk/study note: behavior is platform-conditional (`__CYGWIN__` vs overlapping `MAP_FIXED` mappings), so portability and VM semantics are central to understanding failures.

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash-mm-order.c`
Purpose: order-table bucket allocator where each hash-order level gets its own separately allocated bucket array. Important symbols: backend functions plus `lttng_ust_fls_ulong`-based `bucket_at`, exported `lttng_ust_lfht_mm_order`; deps: `rculfhash-internal.h`, `common/utils.h`. Integration role: fallback/default backend when mmap is unsuitable, especially 32-bit or effectively unbounded tables; risk/study note: lookup math depends on split-ordered indexing correctness, so the `order` calculation is a key study point.

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash.c`
Purpose: core lock-free, split-ordered, RCU-protected hash table implementation supporting lookup, traversal, add, add-unique, replace, delete, create, and destroy. Important symbols: flag helpers (`REMOVED_FLAG`, `BUCKET_FLAG`, `REMOVAL_OWNER_FLAG`), bit-reversal helpers, `_lttng_ust_lfht_add`, `_lttng_ust_lfht_replace`, `_lttng_ust_lfht_del`, `_lttng_ust_lfht_gc_bucket`, `lttng_ust_lfht_new`, iterator APIs; deps: liburcu pointer/atomic/compiler primitives, pthread mutexes, backend vtables from `rculfhash.h`. Integration role: foundational concurrent container used inside LTTng-UST with explicit RCU read-side requirements and backend-pluggable bucket storage; risk/study note: correctness hinges on pointer low-bit tagging, retry loops, and GC-after-logical-delete, and this port explicitly removed auto-resize/accounting features despite declarations remaining in the public header.

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash.h`
Purpose: public API for the userspace RCU lock-free hash table. Important symbols: `struct lttng_ust_lfht_node`, `struct lttng_ust_lfht_iter`, `lttng_ust_lfht_*` operations, creation flags, MM backend vtable, iteration macros; deps: `pthread.h`, `urcu/compiler.h`, caller-supplied RCU flavor. Integration role: embeds nodes into caller objects and defines the concurrency contract that all readers/writers must be registered RCU readers; risk/study note: many functions are declared but not shown here (`count_nodes`, `resize`), and the header keeps compatibility/semantic documentation that is more detailed than the stripped implementation.

## `sources/lttng-ust/src/lib/lttng-ust/strerror.c`
Purpose: maps `lttng_ust_error_code` values to human-readable strings. Important symbols: `CODE_OFFSET`, `ustcomm_readable_code[]`, `lttng_ust_strerror`; deps: `<lttng/ust-error.h>`. Integration role: library-side canonical error string provider for UST error enums; risk/study note: API expects `0` or negative enum values, so positive error codes intentionally collapse to `"Unknown error"`.

## `sources/lttng-ust/src/lib/lttng-ust/tracef.c`
Purpose: implements `tracef`-style varargs and `va_list` wrappers around a hidden tracepoint provider. Important symbols: `lttng_ust__tracef`, `lttng_ust__vtracef`, `LTTNG_UST_TRACELOG_VARARG`, `LTTNG_UST_TRACELOG_VALIST`, provider callback `lttng_ust_tracepoint_cb_lttng_ust_tracef___event`; deps: `common/tracer.h`, `tracelog-internal.h`, generated provider header. Integration role: convenience API turning printf-style messages into tracepoint events with caller IP capture; risk/study note: formatting work happens before callback emission, so malloc/vsnprintf paths matter for hot-path cost and reentrancy analysis.

## `sources/lttng-ust/src/lib/lttng-ust/tracelog-internal.h`
Purpose: shared formatting macros used by both `tracelog` and `tracef`. Important symbols: `LTTNG_UST_TRACELOG_VARARG`, `LTTNG_UST_TRACELOG_VALIST`, stack buffer `LTTNG_TRACE_PRINTF_BUFSIZE`, special-case `%s` fast path; deps: caller-provided `callback`, `caa_unlikely`, `vsnprintf`, `malloc/free`, `lttng_ust_runtime_bug_on`. Integration role: centralizes safe message assembly and dynamic fallback allocation for trace logging APIs; risk/study note: macros intentionally avoid needless `free`, but they still allocate on oversize messages and rely on callers to provide surrounding includes/types.

## `sources/lttng-ust/src/lib/lttng-ust/tracelog.c`
Purpose: generates per-loglevel `tracelog` entrypoints through a macro template. Important symbols: `LTTNG_UST_TRACELOG_CB(level)` and the emitted `lttng_ust__tracelog_*` / `lttng_ust__vtracelog_*` functions for all UST log levels; deps: same as `tracef.c` plus tracelog provider header. Integration role: bridges logging-style APIs to tracepoints with explicit file/line/function metadata; risk/study note: code generation via macro expansion hides the concrete symbol set, so this file is best read alongside the provider header and public declarations.

## `sources/lttng-ust/src/lib/lttng-ust/ust_lib.c`
Purpose: probe-definition translation unit for the `lttng_ust_lib` provider. Important symbols/config: `LTTNG_UST_TRACEPOINT_PROVIDER_HIDDEN_DEFINITION`, `LTTNG_UST_TRACEPOINT_CREATE_PROBES`, `LTTNG_UST_TP_IP_PARAM ip`; deps: `ust_lib.h`. Integration role: single TU that instantiates tracepoint probes declared in the provider header; risk/study note: almost all behavior comes from macro side effects, so the include order and defines are the real implementation.

## `sources/lttng-ust/src/lib/lttng-ust/ust_lib.h`
Purpose: tracepoint provider definition for shared-library lifecycle metadata. Important symbols: provider `lttng_ust_lib`, events `load`, `build_id`, `debug_link`, `unload`; deps: `<lttng/tracepoint.h>`, generated `<lttng/tracepoint-event.h>`. Integration role: schema for emitting library base address, path, size, build ID, debug-link CRC/name, and unload notifications; risk/study note: `ip` is intentionally marked unused in fields, so it is carried for callsite consistency rather than payload output.

## `sources/lttng-ust/src/python-lttngust/Makefile.am`
Purpose: Automake wrapper for building/installing Python bindings through `setup.py`. Important configuration: `STATIC_BINDINGS_DEPS`, generated deps (`version.py`, `setup.py`), Python-version-specific `PY_INSTALL_OPTS`, recorded install manifest `installed_files.txt`; deps: Autotools variables and Python. Integration role: copies source files into builddir, runs `setup.py build/install`, and synthesizes an uninstall target by replaying recorded installed paths; risk/study note: uninstall relies on `xargs rm -rf` over a generated file list, so correctness of `installed_files.txt` is critical.

## `sources/lttng-ust/src/python-lttngust/lttngust/__init__.py`
Purpose: package initializer exposing version metadata and eagerly starting the agent side effects. Important symbols: `__version__`, `__soname_major__`, `import lttngust.agent`; deps: generated `version.py`. Integration role: importing the package immediately creates daemon threads and registers the application per the comment; risk/study note: import-time side effects are deliberate and can surprise code that only expected metadata access.

## `sources/lttng-ust/src/python-lttngust/lttngust/agent.py`
Purpose: Python logging agent that connects to LTTng session daemons, registers itself, and toggles a logging handler based on remote commands. Important symbols/config: `_TcpClient`, protocol version `_PROTO_MAJOR/_MINOR`, env-driven `_REG_TIMEOUT` and `_RETRY_REG_DELAY`, `_init_threads`, `_get_port_from_file`, `_get_ust_app_path`; deps: `logging`, `socket`, `threading`, package modules `cmd`, `loghandler`, `compat`, `debug`. Integration role: runtime bridge between Python `logging` and LTTng control plane, with separate daemon threads for app/system/user session daemons; risk/study note: `recv()` assumes full header/payload arrival in one call, `_get_port_from_file` uses `or` and effectively accepts any integer, and import-time initialization plus infinite reconnect loops are the main robustness points to inspect.

## `sources/lttng-ust/src/python-lttngust/lttngust/cmd.py`
Purpose: binary protocol codec for agent/server commands and replies. Important symbols: `_server_cmd_header_struct`, `_ServerCmd*` classes, `_ClientCmdReply*`, `_ClientRegisterCmd`, `_SERVER_CMD_ID_TO_SERVER_CMD`; deps: `struct`, `lttngust.debug`. Integration role: defines the wire format used by `agent.py` to decode server commands (`list`, `enable`, `disable`, `registration done`) and send replies/register messages; risk/study note: parsing is minimal and trusts sizes from the peer, so the exact big-endian layouts are the main ABI surface.

## `sources/lttng-ust/src/python-lttngust/lttngust/compat.py`
Purpose: compatibility helper for deprecated `time.clock()`. Important symbol: `_clock()` chooses `time.perf_counter()` for Python > 3.2 else `time.clock()`; deps: `sys`, `time`. Integration role: shared time source for debug logging and registration timeout accounting across Python versions; risk/study note: very small shim, but it preserves Python 2 support assumptions throughout the package.

## `sources/lttng-ust/src/python-lttngust/lttngust/debug.py`
Purpose: opt-in debug/warning printer controlled by `LTTNG_UST_PYTHON_DEBUG`. Important symbols: `_ENABLE_DEBUG`, `_pwarning`, `_pdebug`; deps: `inspect` only when enabled, `compat._clock()`, `sys.stderr`. Integration role: low-overhead no-op logging by default, with enriched caller-name/timestamp output when debugging is enabled; risk/study note: debug mode uses `inspect.stack()`, which is relatively expensive and intentionally avoided otherwise.

## `sources/lttng-ust/src/python-lttngust/lttngust/loghandler.py`
Purpose: `logging.Handler` subclass that forwards Python log records into the native UST Python agent shared library. Important symbols: `_Handler`, `_LIB_NAME = liblttng-ust-python-agent.so.<soname>`, `emit()` calling `py_tracepoint`; deps: `logging`, `ctypes`, generated `__soname_major__`. Integration role: actual emission hook attached/removed by `agent.py` in response to session daemon enable/disable commands; risk/study note: native library load happens in handler construction and `emit()` passes raw encoded fields without local exception handling.

## `sources/lttng-ust/src/python-lttngust/lttngust/version.py.in`
Purpose: template for generated Python package version constants. Important symbols: `__version__`, `__soname_major__`; deps: Autoconf substitutions `@PACKAGE_VERSION@`, `@LTTNG_UST_LIB_SONAME_MAJOR@`. Integration role: single source for Python package/versioned SONAME coordination; risk/study note: pure build-generated metadata.

## `sources/lttng-ust/src/python-lttngust/setup.py.in`
Purpose: Python packaging/install script template for the `lttngust` package. Important configuration: distutils vs setuptools split at Python 3.12, Debian `posix_local` monkeypatch, post-install `PYTHONPATH` warning, `packages=['lttngust']`; deps: Python packaging stdlib/tooling. Integration role: build/install entrypoint invoked by `Makefile.am`; risk/study note: custom `sysconfig.get_preferred_scheme` patch is packaging-environment-sensitive, and the classifier list has a missing comma between Python 3 and Topic strings.

## `sources/lttng-ust/tests/Makefile.am`
Purpose: top-level test suite orchestration. Important configuration: `SUBDIRS = utils unit compile benchmark regression`, TAP `LOG_DRIVER`, `TESTS` list with unit/regression programs and optional C++ test, `check-loop`; deps: Autotools TAP harness and `tests/utils/tap-driver.sh`. Integration role: central manifest wiring all test families into `make check`; risk/study note: actual runtime coverage depends on built subdirs and platform feature gates like `HAVE_CXX`.

## `sources/lttng-ust/tests/benchmark/Makefile.am`
Purpose: build rules for the microbenchmark pair. Important configuration: `bench1` without tracing, `bench2` with `-DTRACING`, both linked to `liblttng-ust.la`, helper scripts `test_benchmark` and `ptime`; deps: benchmark sources and library. Integration role: A/B benchmark harness to compare raw loop overhead vs tracepoint-enabled loop; risk/study note: benchmark meaning depends on compiler optimization and runtime tracing state, not just source structure.

## `sources/lttng-ust/tests/benchmark/bench.c`
Purpose: multithreaded benchmark loop measuring iterations over a small barrier-heavy work function, optionally including a tracepoint. Important symbols/config: `TRACING`, `do_stuff()`, `function()`, `test_go/test_stop`, CLI `nr_threads duration [-v]`; deps: pthreads, `urcu/compiler.h`, optional `ust_tests_benchmark.h`. Integration role: executable workload for throughput comparison of instrumented vs non-instrumented builds; risk/study note: synchronization is via plain volatile flags plus barriers rather than stronger primitives, so it is a coarse benchmark, not a correctness model.

## `sources/lttng-ust/tests/benchmark/tp.c`
Purpose: probe-instantiation TU for benchmark tracepoints. Important config: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`; deps: `ust_tests_benchmark.h`. Integration role: generates the provider-side code needed by `bench2`; risk/study note: macro-only TU.

## `sources/lttng-ust/tests/benchmark/ust_tests_benchmark.h`
Purpose: benchmark tracepoint provider schema. Important symbols: provider `ust_tests_benchmark`, event `tpbench(int value)` with one integer field; deps: `<lttng/tracepoint.h>`. Integration role: minimal tracepoint definition used to isolate trace emission cost in the benchmark; risk/study note: intentionally tiny payload.

## `sources/lttng-ust/tests/compile/Makefile.am`
Purpose: root compile-test dispatcher for API-compatibility suites. Important configuration: `SUBDIRS = api0 api1`. Integration role: separates legacy API0 and newer API1 compile coverage; risk/study note: build-only coverage, not runtime validation by itself.

## `sources/lttng-ust/tests/compile/api0/Makefile.am`
Purpose: groups API0 compile tests. Important configuration: subdirs `ctf-types`, `hello`, `hello-many`, `same_line_tracepoint`, optional `hello.cxx`; deps: `HAVE_CXX` gate. Integration role: ensures old macro spellings and metadata constructs still compile; risk/study note: scope is API surface compatibility, not semantic verification.

## `sources/lttng-ust/tests/compile/api0/ctf-types/Makefile.am`
Purpose: build rule for the API0 CTF enum/type compile sample. Important configuration: `ctf-types` program sources, link against `liblttng-ust.la`, `-Werror=old-style-definition`; deps: local header and tp TU. Integration role: compile-check for enum metadata macros under legacy API; risk/study note: strict warning-as-error catches header macro regressions.

## `sources/lttng-ust/tests/compile/api0/ctf-types/ctf-types.c`
Purpose: small program emitting events that exercise enum metadata definitions and repeated enum use. Important symbols: `TRACEPOINT_DEFINE`, loops over `tracepoint(..., tptest)` and `tptest_bis`; deps: generated provider header and libc I/O/sleep. Integration role: build/run sample for legacy enum field declarations; risk/study note: includes `atoi` use without shown `<stdlib.h>` include here, so the file is more about macro compile coverage than warning cleanliness on all toolchains.

## `sources/lttng-ust/tests/compile/api0/ctf-types/tp.c`
Purpose: probe-instantiation TU for API0 ctf-types provider. Important config: `TRACEPOINT_CREATE_PROBES`; deps: `ust_tests_ctf_types.h`. Integration role: completes provider generation for the sample.

## `sources/lttng-ust/tests/compile/api0/ctf-types/ust_tests_ctf_types.h`
Purpose: API0 tracepoint schema stressing enum metadata declarations and reuse. Important symbols: `TRACEPOINT_ENUM` for `testenum` and `testenum2`, events `tptest` and `tptest_bis` using `ctf_enum`; deps: `<lttng/tracepoint.h>`. Integration role: compile test for legacy enum metadata emission, duplicate enum references, range/value escaping, and type reusability; risk/study note: good file to compare directly with API1 `ust-fields` equivalents.

## `sources/lttng-ust/tests/compile/api0/hello-many/Makefile.am`
Purpose: build rule for many-event API0 provider compile test. Important configuration: program `hello-many`, legacy provider sources, warning-as-error, README distribution. Integration role: ensures large headers with many events still compile and link under API0.

## `sources/lttng-ust/tests/compile/api0/hello-many/hello-many.c`
Purpose: trivial runtime that emits two events from a provider defining 40 simple events. Important symbols: `TRACEPOINT_DEFINE`, `tracepoint(ust_tests_hello_many, tptest_simple1/34)`; deps: provider header, libc. Integration role: smoke sample for provider expansion size and selective event use; risk/study note: only two events are emitted, so most value is compile-time header expansion coverage.

## `sources/lttng-ust/tests/compile/api0/hello-many/tp.c`
Purpose: probe-instantiation TU for API0 many-event provider. Important config: `TRACEPOINT_CREATE_PROBES`; deps: `ust_tests_hello_many.h`. Integration role: provider code generation counterpart.

## `sources/lttng-ust/tests/compile/api0/hello-many/ust_tests_hello_many.h`
Purpose: large API0 provider defining 40 empty events. Important symbols: `TRACEPOINT_EVENT(... tptest_simple1..40 ...)`; deps: `<lttng/tracepoint.h>`. Integration role: compile-stress test for macro expansion volume and provider/event naming; risk/study note: payloads are empty, so this is about preprocessor/generated code scale rather than serialization semantics.

## `sources/lttng-ust/tests/compile/api0/hello.cxx/Makefile.am`
Purpose: C++ build rule for API0 hello sample. Important configuration: program `hello`, C++ sources `hello.cpp` and `tp-cpp.cpp`, linked to `liblttng-ust.la`. Integration role: confirms legacy tracepoint macros compile cleanly in C++.

## `sources/lttng-ust/tests/compile/api0/hello.cxx/hello.cpp`
Purpose: C++ sample emitting a rich event payload and a signal-handler tracepoint. Important symbols: `TRACEPOINT_DEFINE`, `inthandler`, `tracepoint(ust_tests_hello, tptest, ...)`, enum argument `15`; deps: sockets/network byte order, signal API, provider header. Integration role: compile/run example covering arrays, sequences, strings, floats, enums, and signal-handler emission under API0 C++; risk/study note: signal-handler tracing is intentional test coverage, but async-signal-safety is not analyzed here.

## `sources/lttng-ust/tests/compile/api0/hello.cxx/tp-cpp.cpp`
Purpose: probe-instantiation TU for API0 C++ hello provider. Important config: `TRACEPOINT_CREATE_PROBES`; deps: `ust_tests_hello.h`. Integration role: generates provider-side definitions for the C++ sample.

## `sources/lttng-ust/tests/compile/api0/hello.cxx/ust_tests_hello.h`
Purpose: API0 C++ provider schema with enum metadata and diverse field kinds. Important symbols: enum `my_enum`, event `tptest` with integer, network, array, sequence, string, float, and enum fields, plus `tptest_sighandler`; deps: `<lttng/tracepoint.h>`. Integration role: canonical legacy “rich payload” compile sample; risk/study note: useful side-by-side with API1 equivalent to see naming changes only, not major schema changes.

## `sources/lttng-ust/tests/compile/api0/hello/Makefile.am`
Purpose: build rule for API0 C hello sample. Important configuration: program `hello`, warning-as-error, example makefiles in `EXTRA_DIST`, link to `liblttng-ust.la`. Integration role: primary C compile sample for legacy tracepoint API.

## `sources/lttng-ust/tests/compile/api0/hello/hello.c`
Purpose: C sample emitting a rich event payload with bool support and a signal-handler event. Important symbols: `TRACEPOINT_DEFINE`, `struct mmsghdr` forward-declaration workaround, `tracepoint(... tptest ...)`, `mybool`; deps: networking/signal headers and provider header. Integration role: compile/run coverage for legacy field macros including `_nowrite`, `_hex`, `_network`, text arrays/sequences, and bool serialization; risk/study note: the inet.h workaround documents a toolchain/header warning edge case the project cares about preserving.

## `sources/lttng-ust/tests/compile/api0/hello/tp.c`
Purpose: probe-instantiation TU for API0 C hello provider. Important config: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`; deps: `ust_tests_hello.h`. Integration role: macro-generated provider implementation.

## `sources/lttng-ust/tests/compile/api0/hello/ust_tests_hello.h`
Purpose: API0 provider schema exercising a broad set of field macros, including nowrite, hex, network, sequences, floats, bool, and filter-only fields. Important symbols: event `tptest`, `tptest_sighandler`; deps: `<lttng/tracepoint.h>`, `stdbool.h`, `stddef.h`. Integration role: one of the most comprehensive legacy field-definition compile fixtures; risk/study note: this is the best visible reference for API0 field macro breadth.

## `sources/lttng-ust/tests/compile/api0/same_line_tracepoint/Makefile.am`
Purpose: build rule for same-line tracepoint expansion test under API0. Important configuration: single program `same_line_tracepoint`, linked to `liblttng-ust.la`. Integration role: ensures macro-generated site identifiers survive multiple tracepoints on one source line.

## `sources/lttng-ust/tests/compile/api0/same_line_tracepoint/same_line_tracepoint.c`
Purpose: emits two tracepoints on the same source line. Important symbols/config: `TRACEPOINT_DEFINE`, `TRACEPOINT_CREATE_PROBES`, two `tracepoint()` calls on one line; deps: `ust_tests_sameline.h`. Integration role: regression-style compile/runtime fixture for line-based macro naming collisions; risk/study note: intentionally pathological formatting.

## `sources/lttng-ust/tests/compile/api0/same_line_tracepoint/ust_tests_sameline.h`
Purpose: minimal API0 provider with two empty events and explicit loglevels. Important symbols: `event1`, `event2`, `TRACEPOINT_LOGLEVEL(... TRACE_CRIT)`; deps: `<lttng/tracepoint.h>`. Integration role: supports same-line callsite test and loglevel metadata generation.

## `sources/lttng-ust/tests/compile/api1/Makefile.am`
Purpose: groups API1 compile tests. Important configuration: subdirs `ust-fields`, `hello`, `hello-many`, `same_line_tracepoint`, `test-app-ctx`, optional C++ hello. Integration role: validates current macro namespace and selected newer features like blobs and app context provider integration.

## `sources/lttng-ust/tests/compile/api1/hello-many/Makefile.am`
Purpose: build rules for API1 many-event provider in normal and compat-disabled modes. Important configuration: `hello-many` and `hello-many-compatapi1`, the latter with `-DLTTNG_UST_COMPAT_API_VERSION=1`; deps: `liblttng-ust.la`. Integration role: checks both default headers and strict API1 mode compile.

## `sources/lttng-ust/tests/compile/api1/hello-many/hello-many.c`
Purpose: API1 sample emitting two events from a 40-event provider. Important symbols: `LTTNG_UST_TRACEPOINT_DEFINE`, `lttng_ust_tracepoint(...)`; deps: provider header. Integration role: API1 counterpart to legacy `hello-many`, mainly exercising renamed macros and compat mode variants.

## `sources/lttng-ust/tests/compile/api1/hello-many/tp.c`
Purpose: probe-instantiation TU for API1 many-event provider. Important config: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`. Integration role: provider code generation.

## `sources/lttng-ust/tests/compile/api1/hello-many/ust_tests_hello_many.h`
Purpose: API1 provider defining 40 empty events using the `LTTNG_UST_*` macro namespace. Important symbols: provider `ust_tests_hello_many`, `LTTNG_UST_TRACEPOINT_EVENT` for events 1..40; deps: `<lttng/tracepoint.h>`. Integration role: namespace/compat compile-stress counterpart of the API0 version.

## `sources/lttng-ust/tests/compile/api1/hello.cxx/Makefile.am`
Purpose: C++ build rules for API1 hello sample in default and strict compat-disabled modes. Important configuration: `hello` and `hello-compatapi1`, optional `-DLTTNG_UST_COMPAT_API_VERSION=1`. Integration role: ensures API1 headers remain C++-friendly with and without compat aliases.

## `sources/lttng-ust/tests/compile/api1/hello.cxx/hello.cpp`
Purpose: C++ API1 sample emitting a rich payload and signal-handler event. Important symbols: `LTTNG_UST_TRACEPOINT_DEFINE`, `tracepoint(...)` callsites, `inthandler`; deps: provider header and libc/system headers. Integration role: similar payload coverage to API0 C++ sample, while also validating compat alias availability unless strict mode is used; risk/study note: although under `api1`, this file still calls `tracepoint`, so the compat-disabled target is what really tests alias removal.

## `sources/lttng-ust/tests/compile/api1/hello.cxx/tp-cpp.cpp`
Purpose: probe-instantiation TU for API1 C++ hello provider. Important config: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`. Integration role: generated probe definitions.

## `sources/lttng-ust/tests/compile/api1/hello.cxx/ust_tests_hello.h`
Purpose: API1 C++ provider schema showing renamed enum and field macros. Important symbols: `LTTNG_UST_TRACEPOINT_ENUM`, `lttng_ust_field_enum_value/auto/range`, event `tptest`; deps: `<lttng/tracepoint.h>`. Integration role: direct namespace-modernized counterpart of API0 C++ schema; study note: useful file for mapping old `ctf_*` names to new `lttng_ust_field_*` names.

## `sources/lttng-ust/tests/compile/api1/hello/Makefile.am`
Purpose: build rules for API1 C hello sample with normal and strict API1 variants. Important configuration: warning-as-error, `hello-compatapi1` target with compat aliases disabled. Integration role: core C compile coverage for API1 macro surface.

## `sources/lttng-ust/tests/compile/api1/hello/hello.c`
Purpose: API1 C sample emitting rich field payloads plus blob events and a signal-handler event. Important symbols: `LTTNG_UST_TRACEPOINT_DEFINE`, `lttng_ust_tracepoint(...)`, `tptest_blob`, fixed/variable blob input; deps: provider header and networking/signal headers. Integration role: broad API1 serialization fixture, especially for new blob field macros; risk/study note: pairs well with header below because the blob event is only present in API1.

## `sources/lttng-ust/tests/compile/api1/hello/tp.c`
Purpose: probe-instantiation TU for API1 C hello provider. Important config: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`. Integration role: provider generation.

## `sources/lttng-ust/tests/compile/api1/hello/ust_tests_hello.h`
Purpose: API1 provider schema covering integers, arrays, sequences, strings, floats, bools, filter-only fields, and fixed/variable blob fields with optional media type. Important symbols: events `tptest`, `tptest_sighandler`, `tptest_blob`; deps: `<lttng/tracepoint.h>`, `stdbool.h`, `stddef.h`. Integration role: most feature-rich visible API1 tracepoint schema; risk/study note: blob macros are an API1-specific study target here.

## `sources/lttng-ust/tests/compile/api1/same_line_tracepoint/Makefile.am`
Purpose: build rules for same-line tracepoint test under API1 and strict compat-disabled mode. Important configuration: `same_line_tracepoint` plus `same_line_tracepoint_compatapi1`. Integration role: line-collision regression coverage for modern macro names and compat gating.

## `sources/lttng-ust/tests/compile/api1/same_line_tracepoint/same_line_tracepoint.c`
Purpose: same-line double tracepoint callsite using API1 names. Important symbols/config: `LTTNG_UST_TRACEPOINT_DEFINE`, `LTTNG_UST_TRACEPOINT_CREATE_PROBES`, two `lttng_ust_tracepoint()` invocations on one line. Integration role: modern equivalent of API0 same-line regression.

## `sources/lttng-ust/tests/compile/api1/same_line_tracepoint/ust_tests_sameline.h`
Purpose: minimal API1 provider with two empty events and explicit critical loglevels. Important symbols: `LTTNG_UST_TRACEPOINT_LOGLEVEL(... LTTNG_UST_TRACEPOINT_LOGLEVEL_CRIT)`. Integration role: supports same-line and loglevel metadata compile coverage.

## `sources/lttng-ust/tests/compile/api1/test-app-ctx/Makefile.am`
Purpose: build rules for application-context provider compile sample in normal and strict API1 modes. Important configuration: `hello` and `hello-compatapi1`, link to `liblttng-ust.la`. Integration role: validates that app context provider registration APIs work with tracepoint generation.

## `sources/lttng-ust/tests/compile/api1/test-app-ctx/hello.c`
Purpose: sample that registers a custom dynamic application context provider and emits tracepoints while rotating through dynamic types. Important symbols: thread-local `test_count`, provider callbacks `test_get_size`, `test_record`, `test_get_value`, provider descriptor `myprovider`, register/unregister APIs from internal/public UST context headers; deps: `lttng/ust-events.h`, `lttng/ust-ringbuffer-context.h`, internal `common/ust-context-provider.h`, provider header. Integration role: end-to-end compile/runtime exercise for custom app context serialization and metadata/value paths; risk/study note: this file depends on an internal header and manually mirrors dynamic type sizing/writing logic, so it is a high-value reference for custom context internals.

## `sources/lttng-ust/tests/compile/api1/test-app-ctx/tp.c`
Purpose: probe-instantiation TU for the app-context sample provider. Important config: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`. Integration role: provider code generation.

## `sources/lttng-ust/tests/compile/api1/test-app-ctx/ust_tests_hello.h`
Purpose: API1 provider schema used by the app-context sample. Important symbols: rich payload event `tptest` plus `tptest_sighandler`; deps: `<lttng/tracepoint.h>`. Integration role: normal trace payload used alongside the separately registered custom context provider; study note: unlike the API1 hello sample, this schema has no blob event.

## `sources/lttng-ust/tests/compile/api1/ust-fields/Makefile.am`
Purpose: build rules for API1 enum/field compile sample in normal and strict compat-disabled modes. Important configuration: `ust-fields` and `ust-fields-compatapi1`, warning-as-error, link to `liblttng-ust.la`. Integration role: API1 counterpart to API0 `ctf-types`.

## `sources/lttng-ust/tests/compile/api1/ust-fields/tp.c`
Purpose: probe-instantiation TU for API1 ust-fields provider. Important config: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`. Integration role: generated provider implementation.

## `sources/lttng-ust/tests/compile/api1/ust-fields/ust-fields.c`
Purpose: small runtime that emits events using API1 enum metadata. Important symbols: `LTTNG_UST_TRACEPOINT_DEFINE`, loops over `lttng_ust_tracepoint(... tptest/tptest_bis ...)`; deps: provider header. Integration role: compile/run sample for API1 enum fields and repeated type use; risk/study note: like the API0 version, this is mostly macro coverage.

## `sources/lttng-ust/tests/compile/api1/ust-fields/ust_tests_ust_fields.h`
Purpose: API1 enum/type metadata schema. Important symbols: `LTTNG_UST_TRACEPOINT_ENUM` definitions `testenum`, `testenum2`, events `tptest` and `tptest_bis`; deps: `<lttng/tracepoint.h>`. Integration role: direct API1 namespace migration of the legacy enum compile sample; study note: compare against API0 `ust_tests_ctf_types.h` to see exact macro-name changes.

## `sources/lttng-ust/tests/regression/Makefile.am`
Purpose: regression-test dispatcher. Important configuration: `SUBDIRS = abi0-conflict`. Integration role: isolates targeted regressions from unit/compile suites.

## `sources/lttng-ust/tests/regression/abi0-conflict/Makefile.am`
Purpose: build matrix for ABI0/ABI1 coexistence regression tests. Important configuration: fake ABI0 shared lib `libfakeust0.la`, ABI1-linked `libone.la`, ABI0-linked `libzero.la`, many app variants linked/not linked to UST, dlopen variants, and script `test_abi0_conflict`; deps: `liblttng-ust.la`, libtool modules, local tracepoint header. Integration role: creates explicit process/linkage combinations to test detection of old ABI contamination and load-order behavior; study note: this file is the manifest for the whole regression scenario.

## `sources/lttng-ust/tests/regression/abi0-conflict/app_noust.c`
Purpose: app not linked to liblttng-ust, optionally calling ABI0/ABI1-linked helper libraries. Important symbols/config: `USE_LIBZERO`, `USE_LIBONE`; deps: `libzero.h`, `libone.h`. Integration role: baseline non-UST process for indirect dependency conflict cases; risk/study note: behavior depends entirely on link-time flags chosen in the Makefile.

## `sources/lttng-ust/tests/regression/abi0-conflict/app_noust_dlopen.c`
Purpose: non-UST app that dlopens fake ABI0 and/or ABI1 libraries in specific orders. Important symbols: `struct lib_desc`, `dlopen_abi0`, `dlopen_abi1`, `dlopen_abi0_abi1`, `dlopen_abi1_abi0`, `dlopen_abi1_abi1`; deps: `dlopen`, CLI string parsing. Integration role: explicit load-order regression exerciser for UST ABI conflict detection without static linkage; risk/study note: it only checks `dlopen` success/failure, so the interesting logic lives in constructors and library-side detection.

## `sources/lttng-ust/tests/regression/abi0-conflict/app_ust.c`
Purpose: UST-linked app that emits tracepoints and can also call ABI0/ABI1-linked helper libraries. Important symbols: `LTTNG_UST_TRACEPOINT_DEFINE`, `lttng_ust_tracepoint(ust_tests_hello, tptest, ...)`, optional `USE_LIBZERO/USE_LIBONE`; deps: provider header plus helper libs. Integration role: runtime conflict case where the process already has ABI1 loaded before indirect libraries participate; study note: same payload schema as other hello tests, but the focus is library coexistence.

## `sources/lttng-ust/tests/regression/abi0-conflict/app_ust_dlopen.c`
Purpose: UST-linked app that additionally dlopens fake ABI0/ABI1 libraries in different orders, then emits tracepoints. Important symbols: same `dlopen_*` helpers as non-UST variant plus tracepoint loop; deps: `dlopen`, provider header. Integration role: strongest visible regression case because both static ABI1 presence and dynamic load ordering are combined; risk/study note: this is the scenario most likely to expose constructor-time detection bugs.

## `sources/lttng-ust/tests/regression/abi0-conflict/fake-ust.c`
Purpose: fake ABI0 shim library exposing the legacy-detection symbol and invoking an ABI1 canary constructor-side. Important symbols: `init_usterr`, `ltt_probe_register`, constructor `fake_ust_ctor`; deps: local fake header. Integration role: emulates enough of old `liblttng-ust.so.0` for conflict tests without the real ABI0 library; risk/study note: constructor behavior is intentionally intrusive because it validates symbol interaction across ABIs.

## `sources/lttng-ust/tests/regression/abi0-conflict/fake-ust.h`
Purpose: minimal header describing the fake ABI0 probe descriptor and detection symbol. Important symbols: `struct lttng_probe_desc`, `ltt_probe_register`, `init_usterr`. Integration role: shared contract between fake ABI0 library and dependent tests; study note: only includes the padding needed for the regression, not a full ABI model.

## `sources/lttng-ust/tests/regression/abi0-conflict/libone.c`
Purpose: helper library explicitly linked against ABI1. Important symbols: `libone_dummy()` calling `lttng_ust_after_setns()`, `libone()` printing a message; deps: `<lttng/ust-fork.h>`. Integration role: ensures the process genuinely links against liblttng-ust.so.1 in indirect-dependency test cases; study note: the dummy call is the real linkage anchor.

## `sources/lttng-ust/tests/regression/abi0-conflict/libone.h`
Purpose: declarations for ABI1 helper library entrypoints. Important symbols: `libone_dummy`, `libone`. Integration role: small interface for regression apps.

## `sources/lttng-ust/tests/regression/abi0-conflict/libzero.c`
Purpose: helper library explicitly linked against fake ABI0. Important symbols: `libzero_dummy()` calling `ltt_probe_register`, `libzero()` printing a message; deps: local fake ABI0 header. Integration role: indirect ABI0 dependency injector for conflict scenarios; study note: like `libone_dummy`, the dummy symbol is what matters for linkage.

## `sources/lttng-ust/tests/regression/abi0-conflict/libzero.h`
Purpose: declarations for ABI0 helper library entrypoints. Important symbols: `libzero_dummy`, `libzero`. Integration role: small interface for regression apps.

## `sources/lttng-ust/tests/regression/abi0-conflict/tp.c`
Purpose: probe-instantiation TU for regression hello provider. Important config: `LTTNG_UST_TRACEPOINT_CREATE_PROBES`. Integration role: generated tracepoint implementation for ABI-conflict apps.

## `sources/lttng-ust/tests/regression/abi0-conflict/ust_tests_hello.h`
Purpose: API1 rich-payload provider schema reused by ABI-conflict regression apps. Important symbols: event `tptest` with broad field coverage and `tptest_sighandler`; deps: `<lttng/tracepoint.h>`. Integration role: gives UST-linked regression apps a real tracepoint payload while ABI interactions are exercised.

## `sources/lttng-ust/tests/unit/Makefile.am`
Purpose: unit-test dispatcher. Important configuration: subdirs `gcc-weak-hidden`, `libcommon`, `libmsgpack`, `libringbuffer`, `pthread_name`, `snprintf`, `ust-elf`, `ust-error`, `ust-utils`. Integration role: organizes low-level component tests apart from compile/regression suites.

## `sources/lttng-ust/tests/unit/gcc-weak-hidden/Makefile.am`
Purpose: build rules for weak-hidden symbol behavior test. Important configuration: shared library `libgcc-wh.la` with two CUs, test program linking both `libtap.a` and that library; deps: local helper C files. Integration role: validates toolchain/linker handling of weak hidden symbols across compile units and modules.

## `sources/lttng-ust/tests/unit/gcc-weak-hidden/b.c`
Purpose: secondary compile unit in the main program defining weak hidden symbols and returning their addresses. Important symbols: weak hidden `testint`, `testptr`, `testsym_24_bytes`, functions `testfct_*`; deps: `b.h`. Integration role: provides intra-module comparison points against `main.c`; study note: object sizes vary intentionally to probe toolchain behavior.

## `sources/lttng-ust/tests/unit/gcc-weak-hidden/b.h`
Purpose: declarations for address-return helper functions from `b.c`. Important symbols: `testfct_int/ptr/24_bytes`. Integration role: small interface for the main weak-symbol test.

## `sources/lttng-ust/tests/unit/gcc-weak-hidden/libgcc-wh.h`
Purpose: declarations for weak-symbol helper functions exported by the shared library. Important symbols: `testlibfct1_*`, `testlibfct2_*`. Integration role: lets the main test compare address coalescing inside the shared library.

## `sources/lttng-ust/tests/unit/gcc-weak-hidden/libgcc-wh1.c`
Purpose: first shared-library CU defining weak hidden symbols and returning their addresses. Important symbols: same weak hidden objects as the program-side test, exported `testlibfct1_*`. Integration role: half of the intra-library comparison.

## `sources/lttng-ust/tests/unit/gcc-weak-hidden/libgcc-wh2.c`
Purpose: second shared-library CU mirroring `libgcc-wh1.c`. Important symbols: exported `testlibfct2_*`. Integration role: second half of the intra-library comparison.

## `sources/lttng-ust/tests/unit/gcc-weak-hidden/main.c`
Purpose: TAP test comparing whether weak hidden symbol addresses match across compile units inside the main program and inside a shared library. Important symbols: `match_matrix`, diagnostics, two actual assertions comparing behavior for int vs pointer objects; deps: `tap.h`, helper headers/functions. Integration role: platform/toolchain characterization test rather than a fixed semantic requirement; risk/study note: it does not assert exact match/mismatch, only consistency across object kinds.

## `sources/lttng-ust/tests/unit/libcommon/Makefile.am`
Purpose: build rules for CPU-mask/sysfs helper tests. Important configuration: small helper programs plus TAP tests, linkage to `src/common/libcommon.la`, shell scripts for sysfs-based tests. Integration role: validates parsing and sysfs helper utilities in `common/smp`.

## `sources/lttng-ust/tests/unit/libcommon/get_cpu_mask_from_sysfs.c`
Purpose: CLI wrapper around `get_cpu_mask_from_sysfs()`. Important symbols: buffer sized by `LTTNG_UST_CPUMASK_SIZE`, exit based on return code; deps: `common/smp.h`. Integration role: shell-driven test helper for real or fixture sysfs masks; risk/study note: prints buffer even on failure.

## `sources/lttng-ust/tests/unit/libcommon/get_max_cpuid_from_sysfs.c`
Purpose: CLI wrapper around `_get_max_cpuid_from_sysfs()`. Important symbols: integer result printing and success/failure exit; deps: `common/smp.h`. Integration role: helper binary for shell tests of sysfs CPU parsing.

## `sources/lttng-ust/tests/unit/libcommon/test_get_max_cpuid_from_mask.c`
Purpose: TAP unit test for mask-string parsing. Important symbols: `parse_test_data[]` covering invalid/valid masks with and without trailing newline, `get_max_cpuid_from_mask`; deps: `tap.h`, `common/smp.h`. Integration role: pure parser correctness test for CPU-mask maximum extraction; study note: boundary/error cases dominate this file.

## `sources/lttng-ust/tests/unit/libcommon/test_get_possible_cpus_array_len.c`
Purpose: TAP smoke test for CPU-count helper functions. Important symbols: `get_possible_cpus_array_len`, `get_num_possible_cpus_fallback`; deps: `tap.h`, `common/smp.h`. Integration role: confirms both primary and fallback mechanisms return positive counts on the host.

## `sources/lttng-ust/tests/unit/libmsgpack/Makefile.am`
Purpose: build rule for msgpack writer unit test. Important configuration: `test_msgpack` linked with `libmsgpack.la` and TAP library. Integration role: covers standalone msgpack serialization helper library.

## `sources/lttng-ust/tests/unit/libmsgpack/test_msgpack.c`
Purpose: byte-precise TAP test for msgpack writer output across nil, strings, signed/unsigned integers, doubles, arrays, maps, and nested structures. Important symbols: many expected byte arrays, helper functions using `lttng_msgpack_writer_*`, `NUM_TESTS 23`; deps: `common/msgpack/msgpack.h`, `tap.h`. Integration role: golden-output regression suite for serialization ABI; risk/study note: comments say expected values were derived from `json2msgpack`, but integer-width behavior is manually adjusted to library conventions.

## `sources/lttng-ust/tests/unit/libringbuffer/Makefile.am`
Purpose: build rule for shared-memory ring buffer unit test. Important configuration: `test_shm` linked with `libringbuffer.la`, `liblttng-ust-common.la`, `libcommon.la`, and TAP. Integration role: low-level storage/allocation correctness coverage.

## `sources/lttng-ust/tests/unit/libringbuffer/shm.c`
Purpose: TAP test for POSIX shared-memory object allocation in the ring buffer subsystem. Important symbols: `shm_open`, `shm_object_table_create`, `shm_object_table_alloc`, `zalloc_shm`, `SHM_PATH`; deps: `common/ringbuffer/shm.h`, `common/align.h`, TAP. Integration role: verifies initial truncation/zeroing and space accounting for SHM-backed allocations; risk/study note: test relies on a fixed global SHM path and leaves cleanup to table destruction semantics.

## `sources/lttng-ust/tests/unit/pthread_name/Makefile.am`
Purpose: build rule for pthread naming compatibility test. Important configuration: include paths into top source and test utils, binary `test_pthread_name` linked only with TAP. Integration role: validates utility wrappers without depending on full liblttng-ust linkage.

## `sources/lttng-ust/tests/unit/pthread_name/pthread_name.c`
Purpose: TAP test for `lttng_pthread_{get,set}name_np` wrappers and `lttng_ust_setustprocname()`. Important symbols: name-length boundary cases, expected `-ust` suffix truncation, `ERANGE` handling; deps: `common/compat/pthread.h`, `common/procname.h`, TAP. Integration role: documents exact 16-byte name handling and suffixing behavior; study note: this is a behavioral spec for thread-name mutation.

## `sources/lttng-ust/tests/unit/snprintf/Makefile.am`
Purpose: build rule for safe snprintf test. Important configuration: binary `test_snprintf` linked with `libsnprintf.la` and TAP. Integration role: covers internal formatting wrapper.

## `sources/lttng-ust/tests/unit/snprintf/snprintf.c`
Purpose: one-case TAP test for `ust_safe_snprintf`. Important symbols: expected formatted string with padding/width and leading zeros; deps: `common/safe-snprintf.h`, TAP. Integration role: smoke test of wrapper behavior against a representative format string.

## `sources/lttng-ust/tests/unit/ust-elf/Makefile.am`
Purpose: build rule for ELF metadata/PIC detection tests. Important configuration: binary `ust-elf`, shell script `test_ust_elf`, distributed fixture tree `data/`; deps: `libcommon.la`, `liblttng-ust-common.la`, TAP. Integration role: validates ELF helper library against prerecorded binaries.

## `sources/lttng-ust/tests/unit/ust-elf/REUSE.toml`
Purpose: license metadata for the ELF test fixture subtree. Important configuration: annotates `data/**` as LGPL-2.1-or-later. Integration role: packaging/compliance support for distributed binary/source fixtures; study note: non-code but build/distribution relevant.

## `sources/lttng-ust/tests/unit/ust-elf/data/main.c`
Purpose: minimal source fixture used to produce ELF test artifacts. Important symbols: trivial `main()` with unused buffer. Integration role: provenance for test binaries, not executed directly in the visible suite.

## `sources/lttng-ust/tests/unit/ust-elf/data/pic/hello.c`
Purpose: simple executable source fixture for PIC/PIE detection artifacts. Important symbols: `puts("hello, world")`. Integration role: source for non-library PIC test binaries.

## `sources/lttng-ust/tests/unit/ust-elf/data/pic/libhello.c`
Purpose: simple shared-library source fixture for PIC detection. Important symbols: exported `hello()`. Integration role: source for `.pic` artifact used by the ELF helper tests.

## `sources/lttng-ust/tests/unit/ust-elf/ust-elf.c`
Purpose: TAP test for ELF helpers retrieving memory size, build ID, debug link metadata, and PIC status across multiple architectures and artifact types. Important symbols: `test_elf`, `test_pic`, fixed expected memsz/build-id/CRC constants, `lttng_ust_elf_*` APIs; deps: `common/elf.h`, TAP. Integration role: high-value ABI/tooling regression suite for binary introspection logic; risk/study note: this test depends on exact fixture bytes, so any rebuild of fixtures would require synchronized constant updates.

## `sources/lttng-ust/tests/unit/ust-error/Makefile.am`
Purpose: build rule for UST error-string unit test. Important configuration: `test_ust_error` linked to `liblttng-ust.la` and TAP. Integration role: validates exported error mapping from the actual library.

## `sources/lttng-ust/tests/unit/ust-error/ust-error.c`
Purpose: TAP test for `lttng_ust_strerror()` sign conventions and boundary handling. Important symbols: expected strings for OK, unknown, no-entry, peercred PID errors, tests with positive/negative and out-of-range values; deps: `<lttng/ust-error.h>`, TAP. Integration role: documents that only negative error enums map to specific messages while positive forms generally map to unknown.

## `sources/lttng-ust/tests/unit/ust-utils/Makefile.am`
Purpose: build rules for C and optional C++ tests of public `ust-utils` macros/type traits. Important configuration: `test_ust_utils`, optional `test_ust_utils_cxx`, both linked with `liblttng-ust.la` and TAP. Integration role: ensures utility macros behave the same in C and C++.

## `sources/lttng-ust/tests/unit/ust-utils/ust-utils-common.h`
Purpose: shared TAP test body for `lttng/ust-utils.h` macro/type-trait facilities. Important symbols: `NUM_TESTS 94`, tests for `lttng_ust_stringify`, `lttng_ust_is_signed_type`, `lttng_ust_is_integer_type`, `lttng_ust_is_pointer_type`; deps: `tap.h`, caller must include public utils header first. Integration role: reusable compile-and-run spec across C and C++; study note: because this is a header containing `main()`, include context matters.

## `sources/lttng-ust/tests/unit/ust-utils/ust-utils-cxx.cpp`
Purpose: C++ wrapper that includes the shared `ust-utils` test body. Important symbols: includes `<lttng/ust-utils.h>` and then `extern "C"` wraps `ust-utils-common.h`; deps: C++ build. Integration role: verifies the public macros are C++-compatible with the same behavioral assertions as C.

## `sources/lttng-ust/tests/unit/ust-utils/ust-utils.c`
Purpose: C wrapper that includes the shared `ust-utils` test body. Important symbols: includes `<lttng/ust-utils.h>` then `ust-utils-common.h`. Integration role: baseline C execution of the utility macro/type-trait tests.

## `sources/lttng-ust/tests/utils/Makefile.am`
Purpose: build/distribution rules for the TAP support library and helper scripts. Important configuration: static library `libtap.a`, scripts `tap-driver.sh`, `tap.sh`, `utils.sh`. Integration role: common test harness infrastructure consumed by many unit tests; study note: this is the visible anchor for TAP-based assertions across the suite.
