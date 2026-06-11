## `sources/systemtap/scripts/kprobes_test/stap_probes_test.py`
- Purpose: root-only Python 2 harness that repeatedly generates a SystemTap module, runs it, parses probe-hit results, and classifies candidate kprobes into `passed`, `failed`, `untriggered`, and `unregistered`.
- Important symbols: `BucketSet` persists search state; `register_script()` self-installs into `config_opts['rclocal']`; `update_buckets()` implements the core bisect/1-by-1 elimination state machine; `parse_module_output()` filters out probes that registered but never fired; `run_tests()` loops `gen_module() -> run_module() -> parse_module_output()`.
- Dependencies/config: hard-coupled to `config_opts`, `stap_gen_code.gen_module`, `stap_run_module.run_module`, filesystem state files (`probes_db`, `probes_all`, `probes_current`, `probes_result`, logs), and reboot persistence via `rc.local`.
- Integration role: coordinator for the `scripts/kprobes_test` workflow; it survives crashes by pickling `probes` state, re-enters on boot, and gradually shrinks failing probe sets to isolate bad individual probes or bad combinations.
- Risks/study notes: constructor uses mutable default list arguments throughout `BucketSet`, so instances would share lists if more than one were created; pickle-based state is trusted/local only; heavy use of abrupt `sys.exit`; self-modifying `rc.local` and crash-oriented design are intrusive; classification logic treats “combination fails but partitions pass” as a special interaction bug path (`case 3d`), worth tracing carefully.

## `sources/systemtap/scripts/kprobes_test/stap_run_module.py`
- Purpose: Python 2 helper that launches `staprun` on `probe_module.ko`, optionally runs workload commands, then captures `data.log` until the module unload marker appears.
- Important symbols: `run_module()` is the only real API; it uses `os.spawnvp` for `staprun` and optional `load_cmds`, sends `SIGINT` to stop the module, and copies incremental log output into `config_opts['probes_result']`.
- Dependencies/config: expects `staprun` in `PATH`, `probe_module.ko` in CWD, `config_opts['load_cmds']` as argv lists, and a module that logs `probe_module unloaded`.
- Integration role: execution backend for `stap_probes_test.py`; it hides module lifecycle and produces the result file later parsed into per-probe status.
- Risks/study notes: `select.error` handler references `EINTR` without importing it; log tailing logic repeatedly reopens the file and uses `start_pos/end_pos` offsets manually; fixed retry/timeout behavior may miss slow flushes; cleanup is minimal and assumes single-writer local files.

## `sources/systemtap/scripts/probe_perf/bench.c`
- Purpose: benchmark workload binary instrumented with SDT markers and manual cycle measurements to estimate per-probe overhead across representative algorithms.
- Important symbols: `rdtsc()` serializes with `cpuid` and returns x86_64 cycle counts; `BENCH_*` probe macros from `bench_.h` are emitted around hot operations in `Permute`, `tower`, `Try`, `Innerproduct`, `Trial`, `Quicksort`, `Insert`, `Bubble`, and `Fft`; `*_cycles_idx/avg` globals accumulate up to `CYCLES_HBOUND` samples.
- Dependencies/config: depends on generated `bench_.h`/`bench_.o` from DTrace/SystemTap SDT tooling; `NO_STAP_SDT` disables SDT macros; `LOOP` sets workload repetition count; build assumes x86_64 for meaningful `rdtsc`.
- Integration role: workload source consumed by `bench.sh`; produces both exercised probe sites and self-reported average cycle counts that the shell script combines with SystemTap outputs and wall-clock timing.
- Risks/study notes: old K&R-style C declarations and pervasive globals make maintenance harder; `calloc(CYCLES_HBOUND,sizeof(long))` is assigned to `long (*)[CYCLES_HBOUND]`, which works by layout but is awkward; averages divide by `*_cycles_idx` without zero checks; `rdtsc()` returns `0` on non-x86_64, making results meaningless there.

## `sources/systemtap/scripts/probe_perf/bench.sh`
- Purpose: shell driver that builds the benchmark in several SDT modes, compiles a SystemTap script for it, runs baseline and instrumented executions, and summarizes probe overhead.
- Important symbols/config: `stap_test()` performs `dtrace -G`, header generation, `gcc` compile with `-D<mode> -DLOOP=10`, `stap -p4` module generation, `staprun`, and final `awk` aggregation; supported labels are `NO_STAP_SDT`, `STAP_SDT_V1`, `STAP_SDT_V2`, `STAP_SDT_V3`.
- Dependencies: requires working `dtrace`, `gcc`, SystemTap install tree, `bench_.d`, `bench.stp`, compatible `sys/sdt.h`, `/usr/bin/time`, and `taskset`.
- Integration role: top-level performance experiment harness for comparing static user probes and dynamic instrumentation variants using the same workload binary.
- Risks/study notes: assumes CPU affinity `taskset 1` syntax and specific tool availability; parses human-readable `/usr/bin/time` output, so locale/format drift can break AWK rules; limited error handling and no quoting around some variables make it brittle in unusual paths.

## `sources/systemtap/sdt_types.h`
- Purpose: public SDT/uprobe ABI header defining magic probe type tags and packed entry layouts for user probe metadata formats.
- Important symbols: `UPROBE1_TYPE`, `UPROBE2_TYPE`, `UPROBE3_TYPE`; enum `stap_sdt_probe_type`; structs `stap_sdt_probe_entry_v1` and `stap_sdt_probe_entry_v2`.
- Dependencies/config: relies on fixed-width integer typedefs such as `__uint32_t` and `__uint64_t` being available from prior includes; no own include of `<stdint.h>`.
- Integration role: shared binary-layout contract between code that emits SDT note/probe records and code that parses them.
- Risks/study notes: layout is ABI-sensitive; field order and widths must remain stable; only v1 and v2 structs are defined even though `UPROBE3_TYPE` exists, so v3 handling must live elsewhere.

## `sources/systemtap/session.cxx`
- Purpose: central implementation of `systemtap_session`, covering session initialization, command-line parsing, option validation, temp/cache directory management, kernel metadata loading, error formatting, privilege/server auto-selection, and coloring.
- Important symbols: constructors initialize a very large session state surface; `parse_cmdline()` and `check_options()` encode most CLI semantics; `parse_cmdline_runtime()` selects `kernel`/`dyninst`/`bpf`; `parse_kernel_config/exports/functions()` populate kernel metadata; `modules_must_be_signed()`, `get_mok_info()`, and `enable_auto_server()` drive signed-module/server behavior.
- Dependencies/config: deeply tied to many subsystems via headers (`cache`, `translate`, `buildrun`, `rpm_finder`, `cmdline`, `tapsets`, etc.), libdwfl, NSS, readline/monitor/json feature macros, environment variables like `SYSTEMTAP_TAPSET`, `SYSTEMTAP_RUNTIME`, `SYSTEMTAP_DIR`, `SYSTEMTAP_SIGN`, `SYSTEMTAP_COLORS`, and system files under `/lib/modules`, `/proc`, `/sys`.
- Integration role: effectively the runtime/session nucleus for the translator/driver; most front-end behavior flows through this object before later passes elaborate, translate, compile, or run scripts.
- Risks/study notes: ctor/copy-ctor must stay manually synchronized with `session.h`; option parser mixes validation, side effects, and user messaging, so regressions are easy when adding flags; `create_tmp_dir()` casts away constness on `string::c_str()` for `mkdtemp`, which is undefined behavior in standard C++; several behaviors depend on build-time feature macros and privilege level interactions, so test matrices matter.

## `sources/systemtap/session.h`
- Purpose: declaration hub for `systemtap_session`, related error/interrupt types, statistics metadata, and much of the translator’s shared session state.
- Important symbols: `systemtap_session` fields cover CLI inputs, kernel/runtime config, probe/function/global collections, cache/tempdir state, client/server settings, remote sessions, diagnostics, and feature toggles; `parse_error`, `exit_exception`, `interrupt_exception`; `statistic_decl`.
- Dependencies/config: includes `privilege.h`, `staputil.h`, `stringtable.h`, libdw, NSS-related types via other headers, and many forward declarations to avoid full includes.
- Integration role: primary cross-module state contract used throughout passes 1-5 and supporting utilities; many subsystems depend on its fields being initialized exactly as documented by comments.
- Risks/study notes: the class is large and mutable, with many invariants enforced only by constructor comments; private copy/assign are disabled except for a special clone constructor, so ownership/lifetime rules are manual; header comments explicitly warn that ctor and field list must stay in sync.

## `sources/systemtap/setupdwfl.cxx`
- Purpose: DWFL setup/support layer for pass 2/3 symbol and debuginfo resolution, including kernel/user offline module reporting, sysroot-adjusted search paths, module dependency expansion, debuginfo downloads, and build-id extraction.
- Important symbols: `setup_dwfl_kernel()` overloads and `setup_dwfl_user()` create populated `Dwfl*`; `modname_from_path()` normalizes module filenames; `setup_mod_deps()` and `setup_dwfl_report_kernel_p()` prune kernel-module scanning; `internal_find_debuginfo()` intercepts debuginfo lookup and optionally invokes ABRT; `get_kernel_build_id()` and `download_kernel_debuginfo()` handle kernel debuginfo recovery.
- Dependencies/config: libdwfl/libelfutils, optional `debuginfod`, ABRT helper `abrt-action-install-debuginfo-to-abrt-cache`, `System.map`, `modules.dep`, kernel build trees, `/sys/kernel/notes`, env vars `SYSTEMTAP_DEBUGINFO_PATH`, `DEBUGINFOD_PROGRESS`, and session fields like `sysroot`, `download_dbinfo`, `verbose`.
- Integration role: shared infrastructure that makes probe derivation and symbol resolution work against kernels, kernel modules, user binaries, and their debuginfo sources.
- Risks/study notes: relies on global static state (`current_session_for_find_debuginfo`, offline search globals), so it is not thread-safe; ABRT/debuginfo download path mixes UI, timing, subprocess control, and retry state; full-path/user-module heuristics are intentionally approximate; recursive re-entry after kernel debuginfo download can change behavior materially.

## `sources/systemtap/setupdwfl.h`
- Purpose: public declarations for the DWFL setup helpers and debuginfo utilities implemented in `setupdwfl.cxx`.
- Important symbols: kernel/user `setup_dwfl_*` overloads, `modname_from_path`, `is_user_module`, `internal_find_debuginfo`, ABRT/download helpers, `debuginfo_path_insert_sysroot`.
- Dependencies/config: requires `session.h`, libdwfl types, and `NT_GNU_BUILD_ID` fallback definition.
- Integration role: interface used by other translator components that need prepared DWFL handles or debuginfo helper behavior.
- Risks/study notes: API exposes raw `Dwfl*` ownership and mutable iterator-based user setup, so caller lifetime/cleanup discipline matters.

## `sources/systemtap/stap-authorize-cert.cxx`
- Purpose: small NSS/NSPR utility that imports a client certificate file into a specified certificate database.
- Important symbols: `main()` validates args, initializes NSPR, sets `PK11_SetPasswordFunc(nssPasswordCallback)`, calls `add_client_cert(..., db_nssinit)`, then cleans up; `nsscommon_error()` is the logging callback expected by `nsscommon`.
- Dependencies/config: depends on `nsscommon.h` helpers, NSS/NSPR runtime, and localized message macros from `staputil.h`.
- Integration role: administrative helper for SystemTap compile-server/client certificate trust setup.
- Risks/study notes: argument parsing is minimal and positional only; return value is `secStatus == SECSuccess`, so success returns integer `1` rather than conventional `0`, which may be intentional but is atypical and worth verifying against callers/scripts.

## `sources/systemtap/stap-exporter/Makefile.am`
- Purpose: Automake source for packaging the `stap-exporter` Python service, its man page, default config tree, systemd unit, and sysconfig file.
- Important symbols/config: gated entirely by `HAVE_PYTHON3_PROBES`; `sbin_SCRIPTS = stap-exporter`; target `stap-exporter` is generated from `stap-exporter.in` by substituting `%sysconfdir%`; `install-data-local` copies default assets into `/etc/stap-exporter` and installs service/options files.
- Dependencies: automake install variables, `cpio`, `sed`, systemd-style target paths, Python 3 probe feature configure result.
- Integration role: build/install definition for the Prometheus exporter add-on.
- Risks/study notes: install paths are hardcoded to `$(prefix)/lib/systemd/system` and `$(sysconfdir)/sysconfig`; use of `cpio` means packaging depends on that tool at install time.

## `sources/systemtap/stap-exporter/Makefile.in`
- Purpose: generated Automake output corresponding to `Makefile.am`, carrying configure substitutions and conditional install logic for `stap-exporter`.
- Important symbols/config: preserves `@HAVE_PYTHON3_PROBES_TRUE@` conditionals for `man8_MANS`, `sbin_SCRIPTS`, generated script rule, local install/uninstall hooks, and cleanup.
- Dependencies: configure-time substitutions for toolchain, install dirs, feature flags, Python variables, and standard Automake helper macros.
- Integration role: actual build-system artifact consumed by `make`; operationally mirrors `Makefile.am` but with expanded Automake machinery.
- Risks/study notes: generated file should generally not be hand-edited; useful mainly to confirm how conditionals are materialized and what install targets exist in built tarballs.

## `sources/systemtap/stap-exporter/stap-exporter.in`
- Purpose: Python 3 HTTP exporter that discovers `.stp` scripts in a configured directory, starts/stops them on demand or automatically, and serves each script’s `__prometheus` procfs output over HTTP.
- Important symbols: `Session` models one script and subprocess lifecycle; `SessionMgr` scans available scripts once at startup; `HTTPHandler.do_GET()` maps `/<scriptname>` to `Session.collect_output()`; globals `proc_path_lkm` and `proc_path_bpf` define LKM vs BPF procfs search roots.
- Dependencies/config: generated `script_dir` from `%sysconfdir%`; expects scripts runnable as executables, `stap`’s `-m` module naming to create procfs subdirs, and procfs metrics file `__prometheus`; uses stdlib `http.server`.
- Integration role: lightweight bridge from SystemTap-generated procfs metrics to Prometheus scraping; supports concurrent exporter instances via pid-derived `proc_basename`.
- Risks/study notes: no auth/TLS/rate limiting; script names containing `"autostart"` trigger automatic restart policy by name convention alone; `send_msg` uses mutable default `{}` arg though harmless here; exception handling is broad and hides failure types; `keepalive` controls delayed teardown but only for non-autostart sessions.

## `sources/systemtap/stap-gen-cert.cxx`
- Purpose: utility that creates the SSL/signing certificate database for the SystemTap compile server, optionally with DB password protection and additional DNS names.
- Important symbols: `parse_options()` handles only `-P`; globals `use_db_password`, `cert_db_path`, `dnsNames`; `main()` initializes NSPR/NSS password callback and calls `gen_cert_db()`.
- Dependencies/config: `nsscommon.h` for `server_cert_db_path`, `gen_cert_db`, and password callback; NSPR/NSS libraries.
- Integration role: provisioning tool for compile-server certificate material.
- Risks/study notes: positional non-option parsing is permissive but minimal; all DNS names are concatenated into a comma-separated string for downstream handling; error reporting is mostly delegated to NSS helpers.

## `sources/systemtap/stap-profile-annotate.in`
- Purpose: Python 3 profiling helper that runs an embedded SystemTap script, collects per-buildid/user-address hit counts, resolves them through debuginfod and `eu-addr2line`, and emits annotated source files or stdout.
- Important symbols: embedded `stap_script` aggregates hits by `umodbuildid(uaddr())` and `umodaddr(uaddr())`; `BuildIDProfile` stores address counts and maps them to source lines; `SourceLineProfile.report()` renders hit counts with optional context windows into `profile-<buildid>/...`; CLI supports `-x/-c`, `-d`, `-e`, `-T`, `-w`, `-p`, `-s`, `-v`.
- Dependencies/config: requires `DEBUGINFOD_URLS`, `debuginfod-find`, `eu-addr2line`, a functioning `stap` binary (`@prefix@/bin/stap` by default), and filesystem write access for temp/profile output.
- Integration role: post-processing/reporting tool layered on top of SystemTap profiling probes for source-level hotspot annotation.
- Risks/study notes: a few likely bugs are visible in exception messages (`self.bid`/`DB_URL` typos instead of `self.buildid`/`DB_URLS`); uses `/tmp/<buildid>addrs.txt` predictable filenames rather than secure temp paths for addr lists; path sanitization tries to block `..` escape but is ad hoc; broad exception swallowing can hide failed external-tool resolution.

## `sources/systemtap/stap-server.conf`
- Purpose: tmpfiles.d-style configuration entry creating `/run/stap-server` with mode `0755` owned by `stap-server:stap-server`.
- Important symbols/config: `D /run/stap-server 0755 stap-server stap-server -`.
- Dependencies: systemd-tmpfiles or compatible tmpfiles processor, and existing `stap-server` user/group.
- Integration role: runtime directory provisioning for the SystemTap server component.
- Risks/study notes: ownership assumes service account provisioning happens elsewhere; file contains only runtime-dir policy, no additional service configuration.
