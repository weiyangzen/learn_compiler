## `sources/bpf-next/tools/perf/tests/parse-no-sample-id-all.c`
- Purpose: regression test for parsing non-sample records when `sample_id_all` is not set, matching older kernel output.
- Important symbols: `process_event()` handles `PERF_RECORD_HEADER_ATTR` via `perf_event__process_attr()`, rejects user-defined record types, and parses other records with `evlist__parse_sample()` after `perf_sample__init(..., all=false)`. `test__parse_no_sample_id_all()` synthesizes two ATTR records plus one MMAP record.
- Dependencies/integration: uses perf test harness (`tests.h`), event parsing (`event.h`, `evlist.h`), and sample lifecycle helpers from `util/sample.h`; validates that evlist construction from ATTR records is sufficient for later MMAP parsing.
- Risks/study notes: tightly coupled to legacy “no appended id on non-sample events” behavior; failures here likely mean attr-to-evlist setup or sample tail parsing changed.

## `sources/bpf-next/tools/perf/tests/pe-file-parsing.c`
- Purpose: verifies PE/COFF support in perf when built with libbfd.
- Important symbols/config: `run_dir()` reads a fixed expected build-id from `pe-file.exe`, validates `gnu_debuglink` (`pe-file.exe.debug`), reads the debug file build-id too, loads symbols with `dso__load_bfd_symbols()`, sorts, and looks up `main`.
- Dependencies/integration: gated by `HAVE_LIBBFD_SUPPORT`; depends on `util/build-id.h`, `util/dso.h`, `util/symbol.h`, and test artifacts installed either under `./tests` or `get_argv_exec_path()/tests`.
- Risks/study notes: exact build-id bytes and debuglink name are hardcoded, so the companion PE artifact must stay reproducible.

## `sources/bpf-next/tools/perf/tests/pe-file.c`
- Purpose: trivial source used to build the PE test artifact checked by `pe-file-parsing.c`.
- Important symbols/config: only `main()` returning `0`; the real value is in the comment block documenting the exact MinGW and `objcopy` commands used to create `pe-file.exe` and `pe-file.exe.debug`.
- Dependencies/integration: source for binary-tooling tests, not runtime logic.
- Risks/study notes: any rebuild that changes linker flags, alignment, or debuglink workflow will invalidate the hardcoded expectations in the parser test.

## `sources/bpf-next/tools/perf/tests/perf-hooks.c`
- Purpose: tests perf hook registration, invocation, and crash recovery.
- Important symbols: `the_hook()` mutates a caller-provided flag then triggers `SIGSEGV`; `sigsegv_handler()` calls `perf_hooks__recover()`, restores default handling, re-raises the signal, and exits if recovery fails; `test__perf_hooks()` checks the hook ran and was removed after the fault.
- Dependencies/integration: exercises `perf_hooks__set_hook()`, `perf_hooks__invoke_test()`, and `perf_hooks__get_hook()` from `perf-hooks.h`.
- Risks/study notes: signal-flow correctness is the whole point; if recovery semantics change, this test will fail or terminate the process.

## `sources/bpf-next/tools/perf/tests/perf-record.c`
- Purpose: end-to-end test for recording `PERF_RECORD_*` metadata events and parsing their `perf_sample` fields.
- Important symbols/config: `sched__get_first_possible_cpu()` constrains workload affinity to a single CPU; `test__PERF_RECORD()` builds an `evlist`, prepares a `sleep 1` workload, enables `CPU/TID/TIME` sample bits, mmaps buffers, reads events, parses samples, and validates monotonic time, expected CPU/PID/TID, and presence of `COMM`, `MMAP/MMAP2`, `EXIT`, `libc`, `ld`, and `[vdso]`.
- Dependencies/integration: heavy integration across `record.h`, `evlist.h`, `evsel.h`, `util/mmap.h`, `perf/mmap.h`, `util/sample.h`, and CPU map helpers.
- Risks/study notes: environment-sensitive by design. It assumes certain loader/library MMAPs appear and that the workload can be pinned/opened; failures may come from permissions (`-EACCES` becomes `TEST_SKIP`), distro-specific executable naming, or parser regressions.

## `sources/bpf-next/tools/perf/tests/perf-time-to-tsc.c`
- Purpose: validates conversion consistency between perf time and TSC-like counters.
- Important symbols/config: `TSC_IS_SUPPORTED` gates by arch; `test__perf_time_to_tsc()` records `cpu-cycles:u` for the current process, enables `COMM` records, reads TSC conversion from the mmap page with `perf_read_tsc_conversion()`, changes process name twice around `rdtsc()`, then checks the converted times and TSC values preserve event ordering.
- Dependencies/integration: uses libperf maps (`perf_cpu_map`, `perf_thread_map`), `parse_event()`, `evlist__mmap()`, `tsc_to_perf_time()`, and `perf_time_to_tsc()`.
- Risks/study notes: kernel support is optional (`-EOPNOTSUPP` skips). Ordering assertions are narrow but deliberate: this catches broken conversion math or bad timestamp extraction.

## `sources/bpf-next/tools/perf/tests/pfm.c`
- Purpose: validates `--pfm-events` parsing when libpfm4 support is compiled in.
- Important symbols/config: `count_pfm_events()` counts created evsels; `test__pfm_events()` checks flat event lists; `test__pfm_group()` checks grouped syntax like `{instructions,cycles}` and expected group counts.
- Dependencies/integration: gated by `HAVE_LIBPFM`; uses `parse_libpfm_events_option()` and `evlist__nr_groups()`.
- Risks/study notes: the tables intentionally include malformed/unknown strings (`stereolab`, broken braces) to pin parser behavior, so changes here can be compatibility-sensitive.

## `sources/bpf-next/tools/perf/tests/pmu-events.c`
- Purpose: large correctness suite for generated PMU event tables, alias generation, and metric parsing.
- Important symbols/config: `perf_pmu_test_event` / `perf_pmu_test_pmu` define expected core, uncore, and system PMU aliases; `compare_pmu_events()` and `compare_alias_to_test_event()` do strict field-by-field validation; `test__pmu_event_table()` walks generated tables from `find_core_events_table()` / `find_sys_events_table()`.
- Dependencies/integration: deeply tied to PMU JSON generation (`../pmu-events/pmu-events.h`), PMU alias loading (`pmu_add_cpu_aliases_table()`, `pmu_add_sys_aliases()`), parse-events, metricgroup parsing, and expression evaluation.
- Risks/study notes: very coupled to generated tables and naming conventions. The later metric tests (`test__parsing`, `test__parsing_fake`, `test__parsing_threshold`) also validate that metric expressions and thresholds parse under fake PMUs, with explicit exceptions for known broken metrics (`M1`, `M2`, `M3`).

## `sources/bpf-next/tools/perf/tests/pmu.c`
- Purpose: tests sysfs PMU format parsing, sysfs event parsing, naming rules, name comparison, wildcard matching, and user-config precedence.
- Important symbols/config: `test_pmu_get()` synthesizes a fake sysfs PMU tree with `type`, `format/*`, and `events/test-event`; `test__pmu_format()` and `test__pmu_events()` assert packed `config/config1/config2`; `test__pmu_usr_chgs()` verifies `evsel__set_config_if_unset()` does not overwrite explicit raw/user-set fields.
- Dependencies/integration: uses PMU discovery/parsing infrastructure (`perf_pmus__add_test_pmu()`, `perf_pmu__config_terms()`, `parse_events()`), plus real sysfs scanning in `test__pmu_event_names()`.
- Risks/study notes: mixes synthetic and real-system validation. The event-name policy in `permitted_event_name()` intentionally tolerates legacy cache-event collisions; the fake-PMU tempdir path is central for understanding how perf consumes sysfs format files.

## `sources/bpf-next/tools/perf/tests/sample-parsing.c`
- Purpose: exhaustive serializer/parser round-trip test for `PERF_SAMPLE_*` payloads.
- Important symbols/config: `samples_same()` compares only fields enabled by `sample_type`/`read_format`; `do_test()` synthesizes a `PERF_RECORD_SAMPLE` with deterministic callchain, branch stack, raw data, regs, read group data, stack data, and aux payload, then parses it back with `evsel__parse_sample()`.
- Dependencies/integration: relies on `perf_event__sample_event_size()`, `perf_event__synthesize_sample()`, `__evsel__sample_size()`, and `perf_sample` memory ownership rules.
- Risks/study notes: the `PERF_SAMPLE_MAX` guard is important; if new sample bits are added, this test must be updated instead of silently passing. Branch-stack endianness is explicitly checked via hardcoded expected flag encodings.

## `sources/bpf-next/tools/perf/tests/sdt.c`
- Purpose: validates that SDT probes embedded in the running binary are discovered and cached.
- Important symbols/config: `target_function()` emits `DTRACE_PROBE(perf, test_target)`; `build_id_cache__add_file()` inserts the current binary into the build-id cache; `search_cached_probe()` opens the probe cache and looks for `sdt_perf:test_target`.
- Dependencies/integration: gated by both `HAVE_SDT_EVENT` and `HAVE_LIBELF_SUPPORT`; uses build-id cache and probe-cache APIs.
- Risks/study notes: this is a cache-discovery test, not a full tracing test. It proves ELF/SDT scanning and cache population, not end-to-end event collection.

## `sources/bpf-next/tools/perf/tests/shell/addr2line_inlines.sh`
- Purpose: shell smoke test for inline frame resolution in `perf script`.
- Important symbols/config: records `perf test -w inlineloop 1` with `--call-graph fp`, `dwarf`, and `lbr`; checks `--fields +srcline` output for an inlined line in the 20s and a non-inlined parent in the 30s.
- Dependencies/integration: uses `perf record`, `perf script`, and hardware LBR capability files for gating.
- Risks/study notes: line-number expectations are source-layout-sensitive and will drift if the workload source changes.

## `sources/bpf-next/tools/perf/tests/shell/amd-ibs-swfilt.sh`
- Purpose: verifies AMD IBS `swfilt` format handling and filtering behavior.
- Important symbols/config: checks existence of `ibs_op` PMU and `format/swfilt`; asserts plain modifiers like `/u` fail without `swfilt`; verifies `swfilt/u`, `swfilt=1/k`, `ibs_fetch/swfilt/u`, and system-wide modes; inspects `perf script -F misc` output to ensure filtered samples do not leak unwanted user/kernel samples.
- Dependencies/integration: depends on IBS PMUs in sysfs, `perf_event_paranoid`, and `perf record|script`.
- Risks/study notes: hardware- and privilege-sensitive; many branches deliberately exit `2` for skip rather than failure.

## `sources/bpf-next/tools/perf/tests/shell/annotate.sh`
- Purpose: basic `perf annotate` regression test for file and pipe input.
- Important symbols/config: records `perf test -w noploop`, checks annotated output contains symbol `noploop` and disassembly lines matching `disasm_regex`, then repeats with explicit symbol filtering and forced external disassembler via `--objdump=objdump`.
- Dependencies/integration: uses `lib/perf_has_symbol.sh` to skip if the workload symbol is unavailable.
- Risks/study notes: format matching is intentionally loose but still tied to annotate/stdout formatting and symbol availability.

## `sources/bpf-next/tools/perf/tests/shell/attr.sh`
- Purpose: wrapper script for the perf attribute expectation framework.
- Important symbols/config: resolves `perf` path and runs `python .../lib/attr.py -d .../attr -v -p "$perf_path"`.
- Dependencies/integration: delegates all real logic to `lib/attr.py` and the attr test directory.
- Risks/study notes: this script is only orchestration; failures usually come from the Python harness or missing expectation files.

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_adding_blacklisted.sh`
- Purpose: ensures blacklisted kprobe targets cannot be added and do not appear in listings.
- Important symbols/config: reads `/sys/kernel/debug/kprobes/blacklist`, tries each blacklisted symbol with `perf probe`, and validates stderr against skip/not-found/error regexes; handles a known broken-DWARF path (`decl_line` missing) specially.
- Dependencies/integration: uses shared probe-test environment from `common/init.sh` plus Perl regex checkers.
- Risks/study notes: strongly dependent on kernel blacklist contents and DWARF quality in `vmlinux`.

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_adding_kernel.sh`
- Purpose: broad lifecycle test for kernel probes: add, list, use, duplicate, wildcard, error handling, return probes, and delete.
- Important symbols/config: `TEST_PROBE` defaults to `inode_permission`; exercises `perf probe` add/delete/list variants, `perf stat` on `probe:*`, dry-run, force-add naming (`_N` suffix), wildcard add/remove, non-existing variable handling, and `%return $retval` probing.
- Dependencies/integration: uses `probe_vfs_getname.sh`, shared regex helpers, tracefs/debugfs, and kernel debuginfo when available.
- Risks/study notes: one of the most environment-sensitive shell tests here; many assertions are on exact CLI text and kernel probeability.

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_basic.sh`
- Purpose: simple `perf probe` CLI sanity checks.
- Important symbols/config: optionally validates `--help` manpage text, always validates bare `perf probe` usage output, and checks `--quiet` suppresses output for add/delete.
- Dependencies/integration: uses common init/helpers and requires kprobe support.
- Risks/study notes: help-text tests are brittle by nature and depend on build/manpage integration.

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_invalid_options.sh`
- Purpose: checks that invalid or incompatible `perf probe` options are rejected cleanly.
- Important symbols/config: covers missing values for `-a/-d/-L/-V`, tolerated value omission for `-F/-l`, and a matrix of mutually exclusive option combinations.
- Dependencies/integration: shared regex helper scripts and probe command support.
- Risks/study notes: mostly pins argument-parser diagnostics; exact wording changes can break it.

## `sources/bpf-next/tools/perf/tests/shell/base_probe/test_line_semantics.sh`
- Purpose: validates semantic parsing of `perf probe --line` arguments.
- Important symbols/config: `VALID_PATTERNS` and `INVALID_PATTERNS` are fed directly to `perf probe --line`, checking absence or presence of “Semantic error”.
- Dependencies/integration: shared init helpers; requires kprobe support.
- Risks/study notes: good quick map of accepted line-descriptor grammar visible from tests alone.

## `sources/bpf-next/tools/perf/tests/shell/base_report/setup.sh`
- Purpose: fixture-generation script for `perf report` shell tests.
- Important symbols/config: records a standard `perf.data` using `cpu-clock` and a latency-enabled `perf.data.1` using `--latency` on a parallel shell workload.
- Dependencies/integration: shared report-test environment, regex checkers, and `CURRENT_TEST_DIR`.
- Risks/study notes: later report tests assume these exact files exist and were created successfully.

## `sources/bpf-next/tools/perf/tests/shell/base_report/test_basic.sh`
- Purpose: broad `perf report` CLI regression suite.
- Important symbols/config: checks help text, basic `--stdio` report content, `--show-nr-samples`, `--header-only`, timestamp preservation after tar/xz roundtrip, `--showcpuutilization`, `--pid`, nonexistent `--symbols`, `--symbol-filter`, latency-profile defaults, `--latency`, and `--parallelism`.
- Dependencies/integration: consumes `perf.data` and `perf.data.1` from `setup.sh`, shared regex helpers, and stderr whitelist files.
- Risks/study notes: heavily format-coupled. It is useful as a map of intended report surface area more than as a stable parsing interface.

## `sources/bpf-next/tools/perf/tests/shell/buildid.sh`
- Purpose: end-to-end test of build-id cache add/remove/purge behavior for ELF and optional PE binaries.
- Important symbols/config: builds SHA1/MD5 test binaries from inline C, optionally uses existing `pe-file.exe`, derives build-id via `readelf` or PE `.buildid` extraction, then validates `.build-id` symlink/cache layout, `buildid-cache -l`, `buildid-list`, `buildid-cache -r`, `-p`, and `record --buildid-all`.
- Dependencies/integration: external toolchain (`cc`, `readelf`, `objcopy`, optionally `wine`), build-id cache layout, and the PE test artifact.
- Risks/study notes: a binary-tooling test with many host assumptions; the PE path is especially brittle and gated carefully.

## `sources/bpf-next/tools/perf/tests/shell/c2c.sh`
- Purpose: smoke test for `perf c2c` record/report flows.
- Important symbols/config: first checks whether `perf c2c record` works at all, then records `perf test -w datasym 1`, verifies `perf c2c report --stdio` and `-N` run without failure.
- Dependencies/integration: requires hardware/kernel support for c2c events.
- Risks/study notes: minimal semantic validation; mainly a command-availability and no-crash test.

## `sources/bpf-next/tools/perf/tests/shell/common/check_all_lines_matched.pl`
- Purpose: strict line-by-line validator used by shell tests.
- Important symbols/config: every stdin line must match at least one regex from `@ARGV`; verbosity and max printed mismatches are controlled by environment.
- Dependencies/integration: called from many shell tests to enforce exact output shape.
- Risks/study notes: any extra banner/noise line causes failure, which is intentional.

## `sources/bpf-next/tools/perf/tests/shell/common/check_all_patterns_found.pl`
- Purpose: presence checker for required regex patterns.
- Important symbols/config: scans stdin, records which regexes matched, then fails if any expected pattern was never seen.
- Dependencies/integration: complementary to `check_all_lines_matched.pl`.
- Risks/study notes: does not enforce counts or exclusivity, only existence.

## `sources/bpf-next/tools/perf/tests/shell/common/check_errors_whitelisted.pl`
- Purpose: stderr validator against an allowlist.
- Important symbols/config: reads regexes from a whitelist file, then requires every stdin line to match one of them.
- Dependencies/integration: commonly used for perf stderr, where some warnings are tolerated but unrecognized errors are not.
- Risks/study notes: whitelist maintenance matters; stale regexes can turn harmless stderr changes into failures.

## `sources/bpf-next/tools/perf/tests/shell/common/check_no_patterns_found.pl`
- Purpose: negative matcher for forbidden output.
- Important symbols/config: fails if any provided regex appears in stdin.
- Dependencies/integration: often used to assert absence of segfaults or unexpected messages.
- Risks/study notes: intentionally simple; useful to pair with the positive and whitelist checkers.

## `sources/bpf-next/tools/perf/tests/shell/common/init.sh`
- Purpose: shared shell-test runtime library.
- Important symbols/config: sources `settings.sh` and `patterns.sh`, defines result printers, runmode-based skipping, environment detection (`detect_baremetal`, `detect_intel`, `detect_amd`), probe availability checks, `clear_all_probes()`, and `check_sdt_support()`.
- Dependencies/integration: foundational for most shell tests in this subset.
- Risks/study notes: writes directly to tracing control files, so tests using it assume adequate privilege and tracefs/debugfs layout.

## `sources/bpf-next/tools/perf/tests/shell/common/patterns.sh`
- Purpose: central regex catalog for shell-test output validation.
- Important symbols/config: exports reusable patterns for numbers, dates, addresses, events, paths, perf record/report/trace lines, task names, and segfault detection.
- Dependencies/integration: consumed by shell scripts and Perl validators via environment-variable expansion.
- Risks/study notes: locale is assumed to be `C`; output-format changes ripple widely because many tests share these patterns.

## `sources/bpf-next/tools/perf/tests/shell/common/settings.sh`
- Purpose: shared environment/config defaults for the shell test suite.
- Important symbols/config: selects `CMD_PERF`, defines common sleep workloads, runmode constants, log verbosity, locale `LC_ALL=C`, color escapes, derived directories (`CURRENT_TEST_DIR`, `LOGS_DIR`, `HEADER_TAR_DIR`), and optional parametrization loading.
- Dependencies/integration: sourced early by `init.sh`; many test scripts rely on its exported variables.
- Risks/study notes: behavior changes significantly under `PERFSUITE_RUN_DIR` or alternate runmodes.

## `sources/bpf-next/tools/perf/tests/shell/coresight/Makefile`
- Purpose: top-level recursive build/install/clean driver for CoreSight shell-test workloads.
- Important symbols/config: `SUBDIRS` lists `asm_pure_loop`, `memcpy_thread`, `thread_loop`, `unroll_loop_thread`; includes standard perf make fragments.
- Dependencies/integration: plugs CoreSight workload binaries into the perf test build/install flow.
- Risks/study notes: actual binary production is delegated and often gated by `CORESIGHT` and `ARCH=arm64` in subdirs.

## `sources/bpf-next/tools/perf/tests/shell/coresight/asm_pure_loop.sh`
- Purpose: records a deterministic assembly-only workload under CoreSight tracing and sanity-checks AUX output.
- Important symbols/config: sources `lib/coresight.sh`, records `$BIN` with `cs_etm//u`, then calls `perf_dump_aux_verify "$DATA" 10 10 10`.
- Dependencies/integration: depends on the built `asm_pure_loop` binary and CoreSight helper library.
- Risks/study notes: packet-count thresholds are intentionally low to tolerate trace loss.

## `sources/bpf-next/tools/perf/tests/shell/coresight/asm_pure_loop/Makefile`
- Purpose: builds and installs the `asm_pure_loop` test binary.
- Important symbols/config: only builds when `CORESIGHT` is defined and `ARCH` is `arm64`; uses `-nostdlib -static` to preserve exact instruction layout.
- Dependencies/integration: includes a local `Makefile.miniconfig` and perf install variables.
- Risks/study notes: silent no-op on unsupported configs is expected.

## `sources/bpf-next/tools/perf/tests/shell/coresight/asm_pure_loop/asm_pure_loop.S`
- Purpose: hand-written AArch64 program for trace-decoder validation.
- Important symbols/config: `_start` initializes registers, executes a loop with `nop`s, a conditional indirect branch to `skip`, then exits via syscall `93`.
- Dependencies/integration: consumed by the CoreSight shell test and built statically without libc.
- Risks/study notes: instruction layout is the test data; even small edits change expected trace characteristics.

## `sources/bpf-next/tools/perf/tests/shell/coresight/memcpy_thread/Makefile`
- Purpose: builds/install the `memcpy_thread` workload.
- Important symbols/config: arm64/CoreSight-gated `$(CC) $(BIN).c -o $(BIN) -pthread`.
- Dependencies/integration: part of CoreSight workload set.
- Risks/study notes: no logic beyond build gating.

## `sources/bpf-next/tools/perf/tests/shell/coresight/memcpy_thread/memcpy_thread.c`
- Purpose: multi-threaded memcpy workload for generating memory-heavy trace.
- Important symbols/config: `struct args` carries loop count and buffer size; `thrfn()` allocates src/dst buffers and repeats `memcpy`; `main()` validates copy size, thread count, and loop count, then spawns up to 256 threads.
- Dependencies/integration: plain pthread workload invoked by CoreSight shell wrappers.
- Risks/study notes: memory is intentionally not freed before exit; range checks are the main guardrail against pathological invocations.

## `sources/bpf-next/tools/perf/tests/shell/coresight/memcpy_thread_16k_10.sh`
- Purpose: runs `memcpy_thread` with a fixed parameter set and validates AUX trace content.
- Important symbols/config: `ARGS="16 10 1"` and `perf_dump_aux_verify "$DATA" 10 10 10`.
- Dependencies/integration: wrapper over `lib/coresight.sh` and the workload binary.
- Risks/study notes: mainly a reproducible canned scenario for the general CoreSight verifier.

## `sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop/Makefile`
- Purpose: builds/install the `thread_loop` workload.
- Important symbols/config: arm64/CoreSight-gated build with `-pthread`.
- Dependencies/integration: part of CoreSight thread-ID and loop tests.
- Risks/study notes: straightforward build wrapper.

## `sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop/thread_loop.c`
- Purpose: lightweight threaded busy-loop workload, optionally printing thread IDs for trace correlation.
- Important symbols/config: defines `gettid()` via syscall; `thrfn()` prints the TID when `SHOW_TID` is set, then runs an inline-asm increment loop; `main()` validates thread/loop counts and spawns workers.
- Dependencies/integration: used by TID-verification shell tests and CoreSight AUX decoders.
- Risks/study notes: the inline asm is intentionally simple to make trace-to-thread matching easier.

## `sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop_check_tid_10.sh`
- Purpose: verifies that 10 worker thread IDs appear in CoreSight AUX metadata.
- Important symbols/config: runs `SHOW_TID=1 perf record -s ... thread_loop 10 1`, captures stdout, then calls `perf_dump_aux_tid_verify`.
- Dependencies/integration: depends on `thread_loop` printing decimal TIDs and the helper mapping them against `CID=`/`VMID=` dump entries.
- Risks/study notes: good example of cross-checking workload stdout against decoded trace metadata.

## `sources/bpf-next/tools/perf/tests/shell/coresight/thread_loop_check_tid_2.sh`
- Purpose: same TID/AUX correlation test as above, but with a smaller thread count and longer loop count.
- Important symbols/config: `ARGS="2 20"`.
- Dependencies/integration: same CoreSight helper path.
- Risks/study notes: likely meant to cover a less concurrent but longer-lived tracing scenario.

## `sources/bpf-next/tools/perf/tests/shell/coresight/unroll_loop_thread/Makefile`
- Purpose: builds/install the `unroll_loop_thread` workload.
- Important symbols/config: arm64/CoreSight-gated pthread build.
- Dependencies/integration: part of CoreSight stress workloads.
- Risks/study notes: no runtime logic here.

## `sources/bpf-next/tools/perf/tests/shell/coresight/unroll_loop_thread/unroll_loop_thread.c`
- Purpose: generates extremely long straight-line instruction runs to stress CoreSight trace capture/decoding.
- Important symbols/config: `thrfn()` executes nested macro-expanded inline asm, effectively huge repeated `add` sequences inside a 10,000-iteration loop; `main()` spawns up to 256 threads.
- Dependencies/integration: workload for `unroll_loop_thread_10.sh`.
- Risks/study notes: the unrolled asm is the interesting artifact; value computation is irrelevant, instruction volume is the point.

## `sources/bpf-next/tools/perf/tests/shell/coresight/unroll_loop_thread_10.sh`
- Purpose: fixed-parameter CoreSight run for `unroll_loop_thread`.
- Important symbols/config: records 10 threads and sanity-checks AUX packet counts with `perf_dump_aux_verify`.
- Dependencies/integration: standard CoreSight wrapper pattern.
- Risks/study notes: another canned trace workload rather than a semantic validator.

## `sources/bpf-next/tools/perf/tests/shell/daemon.sh`
- Purpose: integration tests for `perf daemon` session management.
- Important symbols/config: helpers parse colon-separated `perf daemon -x:` output; `daemon_start()` waits for `perf daemon ping`; tests cover listing sessions, live config reload, stop semantics, switch-output signaling, ping health, and lock-file exclusion.
- Dependencies/integration: uses temp config files, temp base dirs, `perf daemon start/stop/ping/signal`, and shell polling loops.
- Risks/study notes: race-sensitive. The repeated polling and `tail --pid` usage show the expected process-control contract.

## `sources/bpf-next/tools/perf/tests/shell/data_type_profiling.sh`
- Purpose: tests code/data type annotation surfaced by `perf annotate --code-with-type`.
- Important symbols/config: records memory profiles for Rust workload `code_with_type` and C workload `datasym`, then checks annotated output for `# data-type: struct Buf` / `struct buf` in file and pipe modes.
- Dependencies/integration: requires `perf mem`, `perf annotate`, and optionally `perf check feature -q rust`.
- Risks/study notes: output strings are tied to workload source/type names, so workload-side renames will break it.

## `sources/bpf-next/tools/perf/tests/shell/diff.sh`
- Purpose: basic smoke test for `perf diff` across two and three input files.
- Important symbols/config: records `perf test -w thloop`, confirms `perf report` sees symbol `test_loop`, then requires `perf diff` output to include that symbol.
- Dependencies/integration: uses `lib/perf_has_symbol.sh` to skip if the workload symbol is unavailable.
- Risks/study notes: validates command path and symbol preservation, not diff accuracy.

## `sources/bpf-next/tools/perf/tests/shell/drm_pmu.sh`
- Purpose: tests that DRM PMU events are listable and usable via `perf stat`.
- Important symbols/config: opens every `/dev/dri/*` character device with major 226 to populate `/proc/$$/fdinfo`, then iterates `perf list --raw-dump drm-` events and checks each appears in `perf stat` output.
- Dependencies/integration: depends on DRM devices and perf’s DRM PMU integration.
- Risks/study notes: shell uses `eval` to allocate FDs dynamically; no DRM devices is treated as skip.

## `sources/bpf-next/tools/perf/tests/shell/evlist.sh`
- Purpose: smoke tests for the `perf evlist` subcommand.
- Important symbols/config: validates simple listing of `cpu-clock`, grouped listing for `{cpu-clock,task-clock}` with `-g`, and verbose config display with `-v`.
- Dependencies/integration: depends on successful `perf record` output generation.
- Risks/study notes: the group test tolerates record failure by effectively skipping that subcase.

## `sources/bpf-next/tools/perf/tests/shell/ftrace.sh`
- Purpose: root-only smoke tests for `perf ftrace` list/trace/latency/profile subcommands.
- Important symbols/config: `test_ftrace_list()` collects sleep-related syscall names; `test_ftrace_trace()` verifies one appears in traced output; `test_ftrace_latency()` targets that function; `test_ftrace_profile()` checks for a long `clock_nanosleep` sample line.
- Dependencies/integration: requires root and working ftrace plumbing.
- Risks/study notes: syscall naming is architecture-dependent, so the script discovers candidate names first instead of hardcoding one.

## `sources/bpf-next/tools/perf/tests/shell/header.sh`
- Purpose: validates `perf report --header-only -I` for file and pipe inputs.
- Important symbols/config: records `perf test -w noploop`, dumps header, and checks for common fields like `captured`, `hostname`, `os release`, `cpuid`, `cmdline`, `perf version`, and memory/sibling topology.
- Dependencies/integration: uses record/report flow only.
- Risks/study notes: purely presentation-facing; field labels must remain stable.

## `sources/bpf-next/tools/perf/tests/shell/inject-callchain.sh`
- Purpose: validates `perf inject --convert-callchain` from DWARF to regular callchains.
- Important symbols/config: records with `--call-graph dwarf`, injects to a new file, then diffs `perf report --no-children -q --percent-limit=1` outputs while ignoring lines mentioning `(inlined)`.
- Dependencies/integration: requires DWARF feature support and working inject/report.
- Risks/study notes: comparison is intentionally approximate; it allows inline-frame differences but flags broader semantic drift.

## `sources/bpf-next/tools/perf/tests/shell/jitdump-python.sh`
- Purpose: end-to-end test of Python perf JIT dump support.
- Important symbols/config: sources `setup_python.sh`, checks `python -Xperf_jit` availability, records a tiny Python call stack (`foo`/`bar`/`baz`), runs `perf inject -j`, adds generated `/tmp/jitted-*.so` files to the build-id cache, and verifies symbolized report output.
- Dependencies/integration: depends on Python support for `-Xperf_jit`, dwarf callchains, perf inject JIT processing, and build-id cache operations.
- Risks/study notes: very feature/version dependent; temp-file conventions under `/tmp` are part of the contract.

## `sources/bpf-next/tools/perf/tests/shell/kallsyms.sh`
- Purpose: smoke test for `perf kallsyms`.
- Important symbols/config: checks `/proc/kallsyms` readability, queries `schedule`, treats certain failures as permission-based skips, and confirms a bogus name (`ErlingHaaland`) reports not found.
- Dependencies/integration: relies on kernel symbol exposure and perf’s kallsyms parser.
- Risks/study notes: `kptr_restrict` and permission settings can turn this from functional test into skip.

## `sources/bpf-next/tools/perf/tests/shell/kvm.sh`
- Purpose: smoke tests for `perf kvm` stat, record/report, buildid-list, and live stat modes.
- Important symbols/config: `setup_qemu()` picks an arch-specific `qemu-system-*`, requires `/dev/kvm`, starts a minimal daemonized QEMU, then tests `perf kvm stat record/report`, host-only `kvm record/report`, build-id listing, and live stats under timeout.
- Dependencies/integration: depends on KVM, QEMU, permissions to record KVM events, and perf’s KVM tooling.
- Risks/study notes: startup assumptions are minimal and may be fragile on some arches; most assertions are about command viability and recognizable report text.

## `sources/bpf-next/tools/perf/tests/shell/kwork.sh`
- Purpose: root-only smoke suite for `perf kwork`.
- Important symbols/config: records a short workload, then checks that `report`, `latency`, `timehist`, and `top` emit expected headers.
- Dependencies/integration: requires kernel workqueue tracing support and sufficient privilege.
- Risks/study notes: broad command coverage, shallow semantic checking.

## `sources/bpf-next/tools/perf/tests/shell/lib/attr.py`
- Purpose: Python harness for validating emitted perf event-attr dumps against declarative expectations.
- Important symbols/config: `Event` models attr fields and wildcard/alternation equality; `Test` loads an INI-like test file, applies arch/auxv/kernel gating, runs perf with `PERF_TEST_ATTR=<tmpdir>`, loads generated `event*` files, resolves `group_fd` relationships, and compares expected vs actual both directions.
- Dependencies/integration: driven by `attr.sh` and external test definitions; uses `configparser`, temp dirs, `os.system`, and platform probing.
- Risks/study notes: test configs can embed `auxv` expressions evaluated with `eval()`. The bidirectional comparison model is strict and useful for understanding expected attr surface.

## `sources/bpf-next/tools/perf/tests/shell/lib/coresight.sh`
- Purpose: shared helper library for CoreSight shell tests.
- Important symbols/config: sets `PERFRECOPT="-m ,16M -e cs_etm//u"`, locates workload binary, skips if `cs_etm` PMU is unavailable, and provides `perf_dump_aux_verify()` and `perf_dump_aux_tid_verify()` based on `perf report --dump`.
- Dependencies/integration: central dependency of all CoreSight shell wrappers.
- Risks/study notes: explicitly assumes ETMv4/ETF-like packet names (`I_ATOM_F`, `I_ASYNC`, `I_TRACE_INFO`) and uses rough packet-count thresholds because trace loss is expected.

## `sources/bpf-next/tools/perf/tests/shell/lib/perf_has_symbol.sh`
- Purpose: helper for skipping tests when perf test workloads/symbols were not built.
- Important symbols/config: `perf_has_symbol()` runs `perf test -vv -F "Symbols"` and greps for a symbol; `skip_test_missing_symbol()` exits `2` on absence.
- Dependencies/integration: reused by annotate/diff-style tests.
- Risks/study notes: depends on `perf test` verbose output format.

## `sources/bpf-next/tools/perf/tests/shell/lib/perf_json_output_lint.py`
- Purpose: lints `perf stat -j` style JSON output against a key/type schema.
- Important symbols/config: command-line flags select expected field-count modes; `check_json_output()` validates keys like `counter-value`, `event-runtime`, `metric-threshold`, and basic numeric/string domains.
- Dependencies/integration: consumes JSON-lines input from perf commands and acts as a schema test.
- Risks/study notes: field-count logic contains explicit exceptions for metrics and thresholds, so it is more permissive than a strict schema validator.

## `sources/bpf-next/tools/perf/tests/shell/lib/perf_metric_validation.py`
- Purpose: framework for collecting perf metrics and validating them against value bounds and inter-metric relationships.
- Important symbols/config: `Validator` gathers metrics via `perf stat -j -M`, converts results, generates rules from `perf list -j --details metrics` plus the companion JSON rules file, and applies positive-value, single-metric, and formula-based relationship tests with retry logic for some failures.
- Dependencies/integration: paired with `perf_metric_validation_rules.json`; uses subprocess calls to `perf`, JSON parsing, and optional debug dumps.
- Risks/study notes: heavily environment-dependent and metric-name-sensitive. It is as much a metric-collection harness as a validator.

## `sources/bpf-next/tools/perf/tests/shell/lib/perf_metric_validation_rules.json`
- Purpose: declarative rule set for metric validation.
- Important symbols/config: contains a `SkipList` and `RelationshipRules` covering PMEM/DDR bandwidth sums, NUMA splits, CPI minimum, ratio bounds, topdown hierarchy sums, page-request totals, utilization ordering, LLC/L2 relationships, and frequency bounds.
- Dependencies/integration: consumed by `perf_metric_validation.py`.
- Risks/study notes: rule names directly encode expected metric semantic relationships; this file is the clearest place to study intended metric invariants.

## `sources/bpf-next/tools/perf/tests/shell/lib/probe.sh`
- Purpose: tiny feature-detection helpers for probe/trace command availability.
- Important symbols/config: `skip_if_no_perf_probe()` and `skip_if_no_perf_trace()` look for “is not a perf-command” / “trace command not available”.
- Dependencies/integration: sourced by higher-level probe-related tests.
- Risks/study notes: pure gating logic.

## `sources/bpf-next/tools/perf/tests/shell/lib/probe_vfs_getname.sh`
- Purpose: helper library for probe tests that need a reliable `vfs_getname`-style probe target.
- Important symbols/config: tracks whether `probe:vfs_getname` already exists, provides cleanup, probes `getname_flags` at a discovered source line with several regex fallbacks, and exposes `skip_if_no_debuginfo()` / `skip_no_probe_record_support()`.
- Dependencies/integration: sourced by `test_adding_kernel.sh`.
- Risks/study notes: line-discovery logic is intentionally defensive because kernel source/DWARF differs across versions.

## `sources/bpf-next/tools/perf/tests/shell/lib/setup_python.sh`
- Purpose: chooses a usable Python interpreter for shell tests.
- Important symbols/config: prefers `python3`, falls back to `python`, exports `PYTHON`, otherwise exits `2`.
- Dependencies/integration: sourced by Python-based shell tests like `jitdump-python.sh`.
- Risks/study notes: minimal but important portability shim.
