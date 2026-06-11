## `sources/bpftrace/tests/pre_type_check.cpp`
Purpose: unit-tests the `CreatePreTypeCheckPass()` diagnostics layer before full type resolution. Important symbols: `test()` builds a targeted pass pipeline from parse through map sugar into pre-type-check, captures `ast.diagnostics()`, and checks substring/error-context output; `clean_prefix()` normalizes multiline fixtures. Dependencies/integration: relies on mock `BPFtrace`, mock function metadata, parser, attachpoint/probe expansion, builtin/map-sugar passes, and GoogleTest/GoogleMock matchers. Risks/study notes: this file encodes semantic contract for variable scoping, shadowing, undefined/use-before-assignment warnings, builtin argument-count validation, safe-mode warnings, probe-specific builtin availability, and meta-context restrictions; message text and source-span formatting are part of the tested ABI for diagnostics.

## `sources/bpftrace/tests/probe.cpp`
Purpose: verifies probe short-name aliases and case-insensitive probe parsing by comparing emitted BPF object bytecode for equivalent probe spellings. Important symbols: `gen_bytecode()` runs a near-full compile pipeline through LLVM/codegen and writes `ast::BpfObject` bytes; `compare_bytecode()` asserts equality; `probe_btf` enables BTF-backed tests for `fentry/fexit/iter`. Dependencies/integration: depends on attachpoint expansion, control-flow, BTF parsing, map sugar, named params, clang build, type system/resolver, resource analysis, and compile passes. Risks/study notes: byte-for-byte equality is a strong regression check but can be brittle if unrelated codegen changes alter object layout.

## `sources/bpftrace/tests/procmon.cpp`
Purpose: exercises process-monitor helpers in `util/proc.h`. Important symbols: `create_proc()` error path must report “No such process”; `create_child()` plus `create_proc()` verify liveness transitions when a spawned test program exits. Dependencies/integration: uses `/proc/self/exe` to locate `testprogs/true` beside the test binary and LLVM `toString()` for error rendering. Risks/study notes: assumes Linux `/proc` layout and packaged test program availability.

## `sources/bpftrace/tests/recursion_check.cpp`
Purpose: tests `CreateRecursionCheckPass()` side effects on `BPFtrace::need_recursion_check_`. Important symbols: `test()` parses attachpoints then runs only recursion-check; `has_check` cases show the specific `fentry:vmlinux:queued_spin_lock_slowpath` probe triggers the flag. Dependencies/integration: lightweight pass pipeline with mock function info. Risks/study notes: this is policy-driven; any rename or widened/narrowed recursion criteria must update these expectations.

## `sources/bpftrace/tests/required_resources.cpp`
Purpose: round-trip tests for binary serialization of `RequiredResources`. Important symbols: `save_state()`/`load_state()` coverage includes probe IDs, `system_args` field metadata with `Bitfield`, `maps_info` with `LinearHistogramArgs`, serialized `Probe` objects, and multiple independent members. Dependencies/integration: depends on `FormatString`, `Field`, `SizedType` factories like `CreateInt32()`/`CreateInet()`, and `ProbeType`. Risks/study notes: this is effectively persistence-format coverage; changing serialized layout or variant ordering can silently break compatibility if not kept in sync.

## `sources/bpftrace/tests/resource_analyser.cpp`
Purpose: validates `CreateResourcePass()` output and some diagnostic failures. Important symbols: overloaded `test()` helpers run parse + type resolve + resource analysis, optionally extracting `bpftrace.resources`; assertions cover histogram/lhist map consistency, `printf`/`print` argument sizing, on-stack-limit suppression, and `non_map_print_args` ordering. Dependencies/integration: uses mock `BPFtrace` config (`on_stack_limit`) and no external type metadata. Risks/study notes: resource sizing is sensitive to format-string lowering and struct layout assumptions; failures here often signal stack-usage regressions rather than parsing bugs.

## `sources/bpftrace/tests/result.cpp`
Purpose: sanity-tests the project’s `Result<>`/LLVM-style error wrapper. Important symbols: custom `ErrorInfo` types `NotOK` and `ReallyNotOK`, helpers `alwaysOK`, `alwaysNotOK`, `maybeOK`, and `handleErrors()` behavior for matched vs unmatched error types. Dependencies/integration: directly targets `util/result.h` semantics. Risks/study notes: establishes that `bool(Result)` is the success test and that handled errors collapse back to success.

## `sources/bpftrace/tests/runtime-tests.sh`
Purpose: root-only entrypoint for runtime integration tests. Important configuration: resolves `BPFTRACE_RUNTIME_TEST_EXECUTABLE` from `BPFTRACE_EXECUTABLE` or `../src/bpftrace`, prints `bpftrace --info`, then runs `python3 -u runtime/engine/main.py "$@"`. Dependencies/integration: shell wrapper around the Python runtime engine. Risks/study notes: assumes root and that the built binary lives in the expected relative location.

## `sources/bpftrace/tests/runtime/engine/cmake_vars.py`
Purpose: CMake-substituted feature bridge for the Python runner. Important symbol: `LIBBCC_BPF_CONTAINS_RUNTIME = bool(@LIBBCC_BPF_CONTAINS_RUNTIME@)`. Dependencies/integration: imported by `runner.py` to expose `aot` capability. Risks/study notes: Python `bool()` on substituted literals only works if CMake emits a Python-valid falsy/truthy token the generator expects.

## `sources/bpftrace/tests/runtime/engine/main.py`
Purpose: top-level runtime test orchestrator and filter/allowlist manager. Important symbols: `main()` loads tests via `TestParser.read_all()`, applies positive/negative regex filters from `--filter` or `TEST_FILTER`, tracks failed/skipped/timeouted tests, and prints gtest-style summaries. Dependencies/integration: depends on `parser.TestParser` and `runner.Runner`, including skip/fail formatting helpers `ok/fail/warn`. Risks/study notes: filter parsing uses `:` splitting with `-pattern` negation; allowlist matching is exact `suite.test` text.

## `sources/bpftrace/tests/runtime/engine/parser.py`
Purpose: declarative parser for runtime test case files. Important symbols/configuration: `TestStruct` namedtuple defines the directive schema; `Expect` stores expectation mode; `TestParser.read_all()` walks `./runtime` excluding `engine/scripts/outputs`; `__read_test_struct()` parses directives like `PROG`, `RUN`, `EXPECT_*`, `REQUIRES_FEATURE`, `NEW_PIDNS`, `RETURN_CODE`, `LOCALIZE_TIMESTAMPS`, with multiline continuation based on indentation relative to the previous directive name. Dependencies/integration: consults `Runner.get_bpffeature()` to validate feature names. Risks/study notes: directive parsing is strict and raises `RequiredFieldError`, `UnknownFieldError`, or `InvalidFieldError`; adding directives requires updating both this parser and docs.

## `sources/bpftrace/tests/runtime/engine/runner.py`
Purpose: executes runtime tests, manages environment/setup/cleanup, namespaces, feature gating, output matching, and timeout handling. Important symbols/configuration: `Runner` status enum and helpers; `prepare_bpf_call()` builds `bpftrace --verify-llvm-ir` commands and AOT variants; `get_bpffeature()` parses `bpftrace --info` once via `lru_cache`; `run_test()` handles kernel/version/env/feature skips, `BEFORE/AFTER/SETUP/CLEANUP`, optional new PID namespaces with `unshare`/`nsenter`, attachment notification via `__BPFTRACE_NOTIFY_PROBES_ATTACHED`, and expectation checks for text/regex/file/json/ndjson. Dependencies/integration: imports `cmake_vars`, `LooseVersion`, `subprocess`, `signal`, and environment `BPFTRACE_RUNTIME_TEST_EXECUTABLE`. Risks/study notes: heavy shell/process orchestration is Linux-specific and timing-sensitive; attachment still has a separate hardcoded `ATTACH_TIMEOUT` due to known hangs, so this file is a likely source of flaky CI.

## `sources/bpftrace/tests/runtime/outputs/complex.json`
Purpose: expected JSON fixture for a map with a composite key rendered as `"bpftrace,2"`. Integration role: consumed by runtime tests using exact JSON comparison. Study note: fixture shape confirms keyed map output serializes composite keys as comma-joined strings.

## `sources/bpftrace/tests/runtime/outputs/hist.json`
Purpose: expected histogram JSON output for `@hist`. Integration role: validates bucket array schema with `min/max/count` entries. Study note: includes explicit zero-count buckets, so output normalization preserves empty ranges inside non-empty histograms.

## `sources/bpftrace/tests/runtime/outputs/hist_10g.json`
Purpose: expected histogram output for a large-value bucket. Study note: confirms 64-bit bucket bounds serialize correctly in pretty-printed JSON.

## `sources/bpftrace/tests/runtime/outputs/hist_2args.json`
Purpose: expected histogram output when `hist()` uses a second argument controlling bucket resolution. Study note: long dense fixture encodes exact bucket splitting behavior, so it is a precision contract for histogram formatting.

## `sources/bpftrace/tests/runtime/outputs/hist_multiple.json`
Purpose: expected keyed histogram output with separate series for `"bpftrace"` and `"curl"`. Study note: verifies mixed bucket starts, including a negative/open bucket (`"max": -1` without `min`), and keyed histogram object layout.

## `sources/bpftrace/tests/runtime/outputs/hist_multiple_multiple_keys.json`
Purpose: expected histogram output for multiple composite keys. Study note: confirms composite keys are flattened to strings and each key maps to its own bucket array.

## `sources/bpftrace/tests/runtime/outputs/hist_zero.json`
Purpose: expected empty histogram output. Study note: semantic distinction is empty array `[]`, not omitted field or zero-filled buckets.

## `sources/bpftrace/tests/runtime/outputs/lhist.json`
Purpose: expected linear-histogram JSON fixture. Study note: terminal overflow bucket is represented by an object with only `"min"` and `"count"`.

## `sources/bpftrace/tests/runtime/outputs/lhist_multiple.json`
Purpose: expected keyed linear-histogram output. Study note: verifies keyed object form and that sparse keyed histograms may omit zero buckets except where present in the actual series.

## `sources/bpftrace/tests/runtime/outputs/lhist_zero.json`
Purpose: expected empty linear-histogram output. Integration role: exact-match fixture for zero-event cases.

## `sources/bpftrace/tests/runtime/outputs/map.json`
Purpose: expected map JSON fixture with two string keys. Study note: confirms basic map serialization shape `{ "type": "map", "data": { "@map": { ... }}}`.

## `sources/bpftrace/tests/runtime/outputs/scalar.json`
Purpose: expected scalar map-style output. Study note: scalars are still wrapped under `"type": "map"` and a single map name.

## `sources/bpftrace/tests/runtime/outputs/scalar_str.json`
Purpose: expected scalar string output with escaped newline content. Study note: validates JSON escaping and string preservation.

## `sources/bpftrace/tests/runtime/outputs/stats.json`
Purpose: expected `stats()` aggregate JSON fixture. Study note: aggregate schema uses object fields `count`, `average`, and `total`.

## `sources/bpftrace/tests/runtime/outputs/stats_multiple.json`
Purpose: expected keyed `stats()` output for multiple keys. Study note: validates keyed aggregate object shape rather than array-based formatting.

## `sources/bpftrace/tests/runtime/outputs/tseries.json`
Purpose: expected time-series output fixture. Study note: interval timestamps are serialized as formatted nanosecond strings and values as scalars in an array.

## `sources/bpftrace/tests/runtime/outputs/tseries_avg.json`
Purpose: expected `tseries(..., "avg")` output. Study note: same schema as `tseries.json`, differing only in aggregate values.

## `sources/bpftrace/tests/runtime/outputs/tseries_max.json`
Purpose: expected `tseries(..., "max")` output. Integration role: exact-match fixture for max aggregation.

## `sources/bpftrace/tests/runtime/outputs/tseries_min.json`
Purpose: expected `tseries(..., "min")` output. Study note: verifies minimum aggregation can yield zero-valued intervals.

## `sources/bpftrace/tests/runtime/outputs/tseries_multiple.json`
Purpose: expected keyed time-series output with distinct series `"one"` and `"two"`. Study note: keyed `tseries` uses an object-of-arrays rather than a flat list.

## `sources/bpftrace/tests/runtime/outputs/tseries_zero.json`
Purpose: expected empty time-series fixture. Study note: zero-result time series serialize as an empty array.

## `sources/bpftrace/tests/scopeguard.cpp`
Purpose: tests RAII cleanup behavior of `SCOPE_EXIT`. Important symbols: cases cover normal scope exit, lambda `return`, exception unwinding, and multiple guards. Dependencies/integration: targets `scopeguard.h` macro semantics directly. Risks/study notes: ordering between multiple guards is not asserted, only cumulative effect.

## `sources/bpftrace/tests/self-tests.sh`
Purpose: root-only wrapper to run parser/self-validation over `.bt` scripts in `tests/self`. Important configuration: discovers scripts with `find ... -name \*.bt` and invokes `bpftrace --test` on each. Dependencies/integration: similar binary/env setup to `runtime-tests.sh`. Risks/study notes: xargs-based execution assumes filenames have no embedded newlines.

## `sources/bpftrace/tests/temp.cpp`
Purpose: tests temporary file/directory helpers in `util/temp.h`. Important symbols: `TempFile::create()` with default, invalid, and template patterns; `TempDir::create_file()` with patterned and exact-name modes; `handleErrors()` path checks `EEXIST`. Dependencies/integration: uses POSIX `access()` and `SystemError`. Risks/study notes: validates cleanup-on-destruction and exact-name collision behavior, not only creation.

## `sources/bpftrace/tests/testlibs/CMakeLists.txt`
Purpose: builds shared-library fixtures under `tests/testlibs`. Important configuration: globs `*.c`/`*.cpp`, builds each as `SHARED`, outputs into current binary dir, compiles with `-g -O0`, includes `tests/include`, and post-build removes execute bit via `chmod -x`. Integration role: feeds library/uprobe/USDT tests. Risks/study notes: globbing eases fixture addition but can unintentionally pull stray sources.

## `sources/bpftrace/tests/testlibs/simple.c`
Purpose: minimal shared-library symbol fixture. Important symbol: exported `fun()` with default visibility. Integration role: straightforward target for library symbol resolution tests.

## `sources/bpftrace/tests/testlibs/usdt_tp.c`
Purpose: shared-library USDT probe emitter. Important symbols: `myclock()` emits two `tracetestlib:lib_probe_1` probes and one `tracetestlib2:lib_probe_2` probe using `USDT(...)`. Dependencies/integration: linked into test programs to validate library-based USDT discovery and multiple locations/providers.

## `sources/bpftrace/tests/testlibs/usdt_tp.h`
Purpose: header declaring `long myclock();` with a simple include guard. Integration role: shared between `usdt_tp.c` and test programs.

## `sources/bpftrace/tests/testprogs/CMakeLists.txt`
Purpose: central build script for executable test fixtures. Important configuration: accumulates debug-friendly `testprog_cflags`, conditionally adds frame-pointer flags, builds every C/C++ source as both PIE and non-PIE, special-cases `uprobe_nofp`, optionally builds Go and Rust fixtures, generates `false.bin` via `llvm-objcopy`, packages `archive.zip`, and creates stripped/separate-debug/split-DWARF artifacts plus `.dwp`. Dependencies/integration: requires `llvm-objcopy`, `zip`, and optionally `go`, `rustc`, `llvm-dwp`; links `usdt_lib*` with `usdt_tp`. Risks/study notes: this file defines most binary-layout scenarios the runtime tests depend on, so toolchain differences matter.

## `sources/bpftrace/tests/testprogs/array_access.c`
Purpose: C fixture exercising array, multidimensional array, pointer-array, and flexible-array-like access patterns. Important symbols: structs `A/B/C/D` and probeable helper functions `test_array`, `test_arrays`, `test_struct`, `test_ptr_array`, `test_variable_array`. Integration role: used to validate argument/field access codegen and DWARF/BTF struct walking.

## `sources/bpftrace/tests/testprogs/bitfield_test.c`
Purpose: bitfield layout fixture. Important symbols: structs `Foo` and `Bar` with mixed-width bitfields; `func()` and `func2()` return selected fields after initialization. Integration role: validates bitfield extraction metadata and runtime reads.

## `sources/bpftrace/tests/testprogs/complex_struct.c`
Purpose: fixture with mixed pointer, char array, integer array, and 64-bit array fields. Important symbols: `struct Foo`, `func(struct Foo*)`, heap allocation plus `memcpy` into pointed buffer. Integration role: stresses struct member reading across scalar and aggregate field types.

## `sources/bpftrace/tests/testprogs/disable_aslr.c`
Purpose: wrapper that disables ASLR via `personality(ADDR_NO_RANDOMIZE)` then `execv()`s another program. Integration role: supports deterministic address-based uprobe/watchpoint tests. Risk: depends on kernel honoring personality flags.

## `sources/bpftrace/tests/testprogs/false.c`
Purpose: trivial program returning non-zero. Integration role: source for `false.bin` flat binary generation and negative-exit fixtures.

## `sources/bpftrace/tests/testprogs/fentry_args.c`
Purpose: loops on `syscall(__NR_bpf, cmd, &attr, size)` with user-supplied command/size. Integration role: synthetic syscall source for `fentry` argument capture tests. Risk: spins forever on valid invocation; test harness must terminate it.

## `sources/bpftrace/tests/testprogs/hello_go.go`
Purpose: minimal Go binary fixture. Integration role: tests language-specific symbol handling/build support.

## `sources/bpftrace/tests/testprogs/hello_rust.rs`
Purpose: minimal Rust binary fixture with an extra function `fun1`. Integration role: tests Rust symbol mangling/resolution and non-C language support.

## `sources/bpftrace/tests/testprogs/inline_function.c`
Purpose: exercises inlined and non-inlined calls to the same function. Important symbols: `square()` is `always_inline, used`; direct calls in `main()` should inline, pointer call through `square_ptr` should not. Integration role: supports probe resolution around inline functions and kept symbols.

## `sources/bpftrace/tests/testprogs/intptrcast.c`
Purpose: simple pointer-to-array-of-`uint16_t` argument fixture. Important symbol: `fn(uint16_t nums[])` reads first two elements. Integration role: useful for pointer casting/type-size tests.

## `sources/bpftrace/tests/testprogs/mmap_exec.c`
Purpose: maps arbitrary file bytes as executable memory and jumps into them. Integration role: validates probing of non-ELF executable code blobs such as `false.bin`. Risk: assumes mapped code is valid for direct execution.

## `sources/bpftrace/tests/testprogs/mountns_pivot_wrapper.c`
Purpose: launches another test program inside a private mount namespace after `pivot_root`. Important symbols: `mkdir_recursive()`, bind-mount setup, library-directory bind mounts via `glob()`, `SYS_pivot_root`, and final `execv()`. Integration role: tests path resolution through `/proc/PID/root` when the target lives under a pivoted root, closer to container runtimes. Risks: privileged, Linux-specific, and dependent on host library directory conventions.

## `sources/bpftrace/tests/testprogs/mountns_wrapper.c`
Purpose: simpler mount-namespace wrapper without `pivot_root`. Important symbols: `unshare(CLONE_NEWNS)`, private mount propagation, bind-mount of the testprog directory, then `execv()` of the relocated path. Integration role: validates namespace-aware executable/path discovery for uprobes and USDT.

## `sources/bpftrace/tests/testprogs/multi_procs.c`
Purpose: creates parent/child/grandchild processes with stable names and a probeable `stub()`. Integration role: supports tests around `comm`, parent/child ancestry, and multi-process probe attachment behavior.

## `sources/bpftrace/tests/testprogs/multi_threads.c`
Purpose: creates nested threads with stable names and a probeable `stub()`, inside a forked child so process name is predictable. Integration role: supports `comm`/`pcomm` and thread ancestry tests. Risk: thread naming uses `pthread_setname_np`, so platform scope is Linux/glibc-ish.

## `sources/bpftrace/tests/testprogs/nanosleep_loop.c`
Purpose: tight loop issuing `SYS_nanosleep` 10,000 times with 100 ms sleep duration derived from floating-point nanoseconds math. Integration role: synthetic syscall load generator for tracing/timing tests.

## `sources/bpftrace/tests/testprogs/ptr_to_ptr.c`
Purpose: pointer-to-pointer struct argument fixture. Important symbols: `function(struct Foo **f)` dereferences twice and reads field `a`. Integration role: validates nested pointer chasing.

## `sources/bpftrace/tests/testprogs/simple_struct.c`
Purpose: minimal struct-field access fixture. Important symbols: `struct Foo`, `func(struct Foo*)`, initialized in `main()`. Integration role: baseline for struct argument decoding.

## `sources/bpftrace/tests/testprogs/stack_args.c`
Purpose: function-call fixture with enough integer arguments to force some onto the stack. Important symbol: `too_many_args(...)`. Integration role: validates stack-based argument retrieval beyond register-passed parameters.

## `sources/bpftrace/tests/testprogs/string_args.c`
Purpose: simple function taking two `char *` arguments initialized from stack arrays. Integration role: tests string argument capture.

## `sources/bpftrace/tests/testprogs/struct_array.c`
Purpose: nested struct-array fixture with repeated writes and a clearing loop. Important symbols: structs `T/W/C`, `clear(struct C*)`, and initialized array fields. Integration role: validates deep nested array/struct traversal.

## `sources/bpftrace/tests/testprogs/struct_walk.c`
Purpose: heap-allocated struct-array walking fixture. Important symbols: `clear(struct C*, size_t)` and `print(struct C*, size_t)` with pointer arithmetic. Integration role: exercises struct-array traversal and size-based loops.

## `sources/bpftrace/tests/testprogs/struct_with_union.c`
Purpose: struct containing a union field. Important symbols: `union N`, `struct Foo`, `func(struct Foo*)`. Integration role: tests union-containing struct layout handling.

## `sources/bpftrace/tests/testprogs/syscall.c`
Purpose: configurable syscall generator CLI for runtime tests. Important symbols: handlers `gen_nanosleep`, `gen_open_openat`, `gen_read`, `gen_execve`, `gen_connect`, helper `get_tmp_file_path`, and `usage()`. Dependencies/integration: uses direct `syscall()` APIs, temp-file cleanup, argument validation, and optional `SYS_open`; acts as a generic workload source for syscall probes. Risks/study notes: `gen_execve` loops `for (int i = 0; i < argc; ++i)` while indexing `argv[3 + i]`, which looks broader than the declared `arg_nm` intent and deserves scrutiny.

## `sources/bpftrace/tests/testprogs/true.c`
Purpose: trivial zero-exit program. Integration role: common benign target for process and path-based tests.

## `sources/bpftrace/tests/testprogs/uprobe_fork_loop.c`
Purpose: infinite loop emitting calls to `uprobeFunction1()` after a `fork()`. Integration role: tests uprobe behavior across forked processes. Risk: both parent and child spin forever until killed.

## `sources/bpftrace/tests/testprogs/uprobe_library.c`
Purpose: small program making libc calls (`fopen`, `fread`, `fclose`). Integration role: target for probing library symbols rather than local functions.

## `sources/bpftrace/tests/testprogs/uprobe_loop.c`
Purpose: infinite loop repeatedly calling `uprobeFunction1()` and `usleep()`. Integration role: canonical stable uprobe target.

## `sources/bpftrace/tests/testprogs/uprobe_namesan.c`
Purpose: tests symbol sanitization/lookup with a function name containing `$`. Important symbol: `fn$()`. Integration role: catches name-mangling or parser escaping issues.

## `sources/bpftrace/tests/testprogs/uprobe_negative_retval.c`
Purpose: emits a range of signed return values from `function1()` and exits with `-100`. Integration role: validates return-value capture and sign handling.

## `sources/bpftrace/tests/testprogs/uprobe_nofp.c`
Purpose: stack-unwinding fixture compiled without frame pointers. Important symbols: call chain `funcA`→`funcB`→`funcC`→`funcD`, global `sink`, infinite loop. Integration role: validates DWARF-based unwinding when frame pointers are absent.

## `sources/bpftrace/tests/testprogs/uprobe_separate_debug.c`
Purpose: simple non-inlined function fixture intended for separate-debuginfo packaging. Integration role: used with stripped/debuglink artifacts generated in CMake.

## `sources/bpftrace/tests/testprogs/uprobe_symres.c`
Purpose: symbol-resolution fixture where `main()` calls `test2()` then sleeps. Integration role: gives time window for resolving nested symbols in a live process.

## `sources/bpftrace/tests/testprogs/uprobe_symres_exited_process.c`
Purpose: similar to `uprobe_symres.c` but sleeps before calling `test2()`. Integration role: likely exercises late attach or exited-process symbol resolution edge cases.

## `sources/bpftrace/tests/testprogs/uprobe_test.c`
Purpose: comprehensive C uprobe fixture covering globals, structs, arrays, `__int128`, branching, nested structs, and repeated calls in a loop. Important symbols: globals `GLOBAL_A..D`, structs `Foo/Bar`, functions `uprobeFunction1`, `uprobeFunction2`, `uprobeFunctionBranching`, `uprobeFunctionBar`, `uprobeFunctionUint128`; commented-out C23 anonymous-type test documents an unsupported/disabled case. Integration role: principal testbed for uprobe argument and return decoding across complex types. Risks/study notes: very broad coverage means changes here can affect many independent runtime tests.

## `sources/bpftrace/tests/testprogs/uprobe_test_cxx.cpp`
Purpose: C++-specific uprobe fixture. Important symbols: struct `Foo` with reference member, class `Bar`, `uprobeFunction1(int&, Foo&, Bar&)`, and `uprobeArray(int (&)[10])`. Integration role: validates C++ references, class layout, and array-reference arguments.

## `sources/bpftrace/tests/testprogs/usdt_args.c`
Purpose: exhaustive USDT argument-location fixture. Important symbols: `all_types_t`, `PROBE_REG`, `PROBE_ADDRESS`, `PROBE_INDEX` macros, compiler-conditional register forcing, and many `USDT(usdt_args, ...)` probes for constants/registers/stack/indexed memory. Integration role: validates argument decoding across width/sign/location combinations. Risks/study notes: highly compiler- and optimization-sensitive by design; comments explicitly note GCC/Clang differences.

## `sources/bpftrace/tests/testprogs/usdt_inlined.c`
Purpose: USDT probes inside always-inlined functions and wrappers. Important symbols: `myclock(int probe_num)`, `mywrapper_inlined()`, `mywrapper()`, and loop emitting probe numbers `999` and `100`. Integration role: tests USDT site discovery and argument capture in inlined code paths.

## `sources/bpftrace/tests/testprogs/usdt_lib.c`
Purpose: executable that repeatedly calls shared-library probe emitter `myclock()`. Integration role: tests USDT probes originating from linked shared libraries.

## `sources/bpftrace/tests/testprogs/usdt_multi_args.c`
Purpose: emits a USDT probe with 12 mixed-width arguments in a loop. Integration role: stresses high-arity USDT argument parsing.

## `sources/bpftrace/tests/testprogs/usdt_multiple_locations.c`
Purpose: emits repeated probes with the same and different names/providers at multiple call sites. Integration role: validates multi-location USDT enumeration and attachment behavior.

## `sources/bpftrace/tests/testprogs/usdt_quoted_probe.c`
Purpose: USDT fixture using a quoted probe name literal `"probe1"`. Integration role: catches parsing differences between identifier-style and string-literal probe names.

## `sources/bpftrace/tests/testprogs/usdt_semaphore_test.c`
Purpose: tests USDT semaphores. Important symbols: `USDT_DEFINE_SEMA`, `USDT_SEMA_IS_ACTIVE`, `USDT_WITH_EXPLICIT_SEMA`, and formatted buffer payload. Integration role: validates semaphore activation and explicit-semaphore probe emission.

## `sources/bpftrace/tests/testprogs/usdt_sized_args.c`
Purpose: emits three USDT probes with 32-bit and 64-bit arguments in a loop. Integration role: focused fixture for argument size handling.

## `sources/bpftrace/tests/testprogs/usdt_test.c`
Purpose: baseline looping USDT emitter with two providers and string payloads. Important symbols: volatile static strings `str1/2/3`, probes `tracetest:testprobe`, `tracetest:testprobe2`, `tracetest2:testprobe2`. Integration role: common runtime USDT target with reduced event frequency for stability.

## `sources/bpftrace/tests/testprogs/wait10.c`
Purpose: sleeps 10 seconds then exits. Integration role: simple long-lived target process.

## `sources/bpftrace/tests/testprogs/wait4_ru.c`
Purpose: forks a child and calls `wait4(..., &rusage)`. Integration role: syscall fixture for wait/rusage argument capture.

## `sources/bpftrace/tests/testprogs/watchpoint.c`
Purpose: allocates memory at/near a fixed address, writes that address to `/tmp/watchpoint_mem`, then mutates one byte in a timed loop. Integration role: supports hardware/software watchpoint tests needing a discoverable target address. Risks: fixed-address `mmap` and tmpfile coordination are environment-sensitive.

## `sources/bpftrace/tests/testprogs/watchpoint_exec.c`
Purpose: maps RWX memory, copies raw `nop; ret` bytes, waits, then executes them. Integration role: tests execute watchpoints on anonymous executable memory.

## `sources/bpftrace/tests/testprogs/watchpoint_func.c`
Purpose: repeatedly increments heap memory both inside probeable function `increment()` and directly in `main()`. Integration role: distinguishes watched accesses inside/outside a specific function.

## `sources/bpftrace/tests/testprogs/watchpoint_func_many_probes.c`
Purpose: invokes `increment()` 20 times on separate heap allocations. Integration role: tests many watchpoint setups or repeated probe hits over multiple allocations.

## `sources/bpftrace/tests/testprogs/watchpoint_func_wildcard.c`
Purpose: generates 21 distinct `increment_N` functions and calls each once. Integration role: validates wildcard probe expansion over many function names.

## `sources/bpftrace/tests/testprogs/watchpoint_threaded.c`
Purpose: performs watchpoint-triggering writes in a worker thread, optionally delayed. Integration role: tests thread-aware watchpoint attachment and late thread creation behavior.

## `sources/bpftrace/tests/testprogs/watchpoint_unwatch.c`
Purpose: increments once through `increment()`, sleeps to allow async `unwatch`, then performs four direct increments. Integration role: validates that unwatching stops subsequent events. Risk: correctness depends on timing, acknowledged by the inline comment.

## `sources/bpftrace/tests/testprogs/work_loop.c`
Purpose: infinite workload loop calling `doWork(int *n, int o)` with changing input. Integration role: generic stable uprobe/function-call target.

## `sources/bpftrace/tests/tools-parsing-test.sh`
Purpose: shell harness to dry-run parse all `tools/*.bt` scripts. Important configuration: requires root, finds tool dir, supports `TOOLS_TEST_OLDVERSION` remapping and `TOOLS_TEST_DISABLE` skips, runs `bpftrace -l` then `--unsafe -v --dry-run`. Integration role: regression test for bundled tool scripts. Risks/study notes: parsing success is checked, not runtime behavior.

## `sources/bpftrace/tests/tracepoint_format_parser.cpp`
Purpose: unit-tests tracepoint format-file parsing into internal `Struct` metadata. Important symbols: `MockTracepointFormatParser` exposes protected `get_tracepoint_struct()`, and tests cover full tracepoint records, arrays, `__data_loc`, integer-type normalization, pointer parsing, and `btf_type_tag("user")` user-space address-space tagging. Dependencies/integration: depends on `tracepoint_format_parser.h`, mock `BPFtrace`, and BTF-aware test fixture `test_btf`. Risks/study notes: this file defines the accepted mini-grammar for kernel tracepoint `format` files; size/sign/type overrides and pointer/address-space handling are explicitly part of the contract.
