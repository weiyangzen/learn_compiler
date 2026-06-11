## `sources/bpf-next/tools/perf/bench/pmu-scan.c`
- Purpose: benchmarks `perf_pmus__scan*()` sysfs PMU discovery paths and validates scan stability across repeated runs.
- Important symbols: `iterations` CLI knob; `struct pmu_scan_result` caches baseline PMU metadata; `save_result()` snapshots initial PMU state; `check_result()` compares later scans against the snapshot; `run_pmu_scan()` times both `perf_pmus__scan_core(NULL)` and full `perf_pmus__scan(NULL)`.
- Dependencies: perf PMU model/types from `util/pmu.h` and `util/pmus.h`, list traversal via `list_for_each`, statistics helpers from `util/stat.h`, parse-options framework.
- Integration role: registered by `builtin-bench.c` under `perf bench internals pmu-scan`; exercises perf’s PMU enumeration code rather than kernel PMU behavior directly.
- Risks: `stats` is initialized once before both benchmark phases, so the second phase reuses first-phase samples and its reported average/stddev is aggregated rather than isolated; `save_result()` assumes PMU topology is stable across the run; failures destroy current PMU cache aggressively via `perf_pmus__destroy()`.
- Study notes: useful as a map of the perf PMU cache lifecycle: scan, inspect aliases/formats/caps, then destroy and rebuild.

## `sources/bpf-next/tools/perf/bench/sched-messaging.c`
- Purpose: hackbench-style scheduler/IPC benchmark with configurable process vs thread mode and pipe vs `socketpair()` transport.
- Important symbols: global knobs `use_pipes`, `nr_loops`, `thread_mode`, `num_groups`; `sender_context` and `receiver_context`; `fdpair()` abstracts IPC primitive; `ready()` implements start barrier via one ready fd and one wake fd; `group()` creates 20 receivers plus 20 senders per group.
- Dependencies: POSIX threads, fork/wait, `poll`, `socketpair`, Linux list API, perf bench output format via `bench_format`.
- Integration role: invoked as `perf bench sched messaging`; models scheduler wakeups plus IPC throughput for many workers.
- Risks: `reap_worker()` uses plain `wait()` instead of `waitpid(worker->pid, ...)`, so process reaping is order-agnostic and depends on all child exits being clean; sender/receiver mallocs abort the whole benchmark on failure; FIFO-like synchronization is minimal and assumes each worker writes exactly one ready byte.
- Study notes: the benchmark topology is fixed at 20 senders/20 receivers per group, with `num_groups` only scaling replication, not per-group fanout.

## `sources/bpf-next/tools/perf/bench/sched-pipe.c`
- Purpose: ping-pong benchmark for two execution contexts exchanging integers over two pipes, optionally nonblocking and/or thread-based.
- Important symbols: `loops`, `threaded`, `nonblocking`, `cgrp_names/cgrps`; `parse_two_cgroups()` parses `SEND,RECV`; `enter_cgroup()` writes PID/TID into cgroup control files; `read_pipe()` optionally waits via epoll; `worker_thread()` performs the write/read loop.
- Dependencies: `pipe2`, `epoll`, pthreads, fork/wait, cgroup helpers from `util/cgroup.h` and `api/fs/fs.h`, perf bench formatting globals.
- Integration role: `perf bench sched pipe`; also doubles as a small cgroup-placement test path for sender/receiver isolation.
- Risks: cgroup setup failures are converted into quiet early return (`return 0`) after cleanup, so benchmark failure can look like success; epoll fd created in `worker_thread()` is never closed; thread/process naming is slightly misleading because `worker_thread()` is reused in both modes.
- Study notes: in process mode the parent runs one endpoint inline and the child runs the other, so only one extra process is created.

## `sources/bpf-next/tools/perf/bench/sched-seccomp-notify.c`
- Purpose: benchmarks seccomp user-notification round trips on repeated `gettid` syscalls, optionally enabling synchronous wake-up mode.
- Important symbols: `loops`, `sync_mode`; helper `seccomp()` wrapper; `user_notif_syscall()` installs a BPF seccomp filter that returns `SECCOMP_RET_USER_NOTIF` for `__NR_gettid`; `user_notification_sync_loop()` receives notifications and replies with `USER_NOTIF_MAGIC`.
- Dependencies: seccomp UAPI (`uapi/linux/seccomp.h`), classic BPF filter definitions, `prctl`, `ioctl(SECCOMP_IOCTL_NOTIF_*)`, fork/wait/kill.
- Integration role: `perf bench sched seccomp-notify`; measures overhead of the kernel-to-userspace seccomp notification path.
- Risks: the usage string contains `secccomp-notify` typo; benchmark hardcodes `gettid` and assumes listener creation is supported by the running kernel; child loops forever until parent kills it, so abnormal parent exit would otherwise leave work running, partially mitigated by `PR_SET_PDEATHSIG`.
- Study notes: compatibility fallback defines `SECCOMP_USER_NOTIF_FD_SYNC_WAKE_UP` and `SECCOMP_IOCTL_NOTIF_SET_FLAGS` if missing from headers, showing intent to build against older userspace headers while targeting newer kernels.

## `sources/bpf-next/tools/perf/bench/synthesize.c`
- Purpose: benchmarks perf synthetic event generation, especially thread-map synthesis at session startup.
- Important symbols: `min_threads`, `max_threads`, `single_iterations`, `multi_iterations`, `run_st`, `run_mt`; `event_count` atomic; `process_synthesized_event()` counts generated events; `do_run_single_threaded()` and `do_run_multi_threaded()` time `__machine__synthesize_threads(...)`.
- Dependencies: perf session/environment/tool abstractions, synthetic event code, thread maps, targets, stats helpers, atomic ops.
- Integration role: `perf bench internals synthesize`; directly exercises perf’s userspace synthesis machinery rather than kernel recording.
- Risks: multi-threaded mode recreates a session every iteration, so measurements include session allocation overhead; `max_threads` defaults to online CPU count only at runtime; averages depend on event count being nonzero, but there is no explicit zero guard before dividing `time_average / event_average`.
- Study notes: single-threaded mode synthesizes against `pid=self`; multi-threaded mode instead targets `cpu_list="0"` and varies the number of synthesis worker threads through perf’s internal threading mode toggles.

## `sources/bpf-next/tools/perf/bench/syscall.c`
- Purpose: simple syscall microbenchmarks for `getppid`, `getpgid`, `fork`, and `execve`.
- Important symbols: `loops`; `test_fork()` and `test_execve()` wrap child lifecycle; `bench_syscall_common()` selects default loop counts, dispatches the target syscall, times the run, and formats output; thin entrypoints map subcommands to syscall IDs.
- Dependencies: standard libc/syscall interfaces, perf bench formatting globals, parse-options.
- Integration role: registered in `builtin-bench.c` as the `syscall` collection.
- Risks: `case __NR_execve:` falls through to `default`, harmless here but easy to misread; uses `/bin/true` unconditionally for exec benchmark; no warmup or affinity control; `loops` is global and reused across invocations.
- Study notes: default loop count is drastically reduced for fork/exec benchmarks (`10000`) vs lightweight syscalls (`10000000`), so output comparability across subcommands is intentionally limited.

## `sources/bpf-next/tools/perf/bench/uprobe.c`
- Purpose: benchmarks overhead of baseline `usleep(1000)` calls versus several BPF uprobe/uretprobe attachment modes.
- Important symbols: `enum bench_uprobe`; `bench_uprobe__setup_bpf_skel()` loads `bench_uprobe.skel.h`, sets `uprobe_opts.func_name = "usleep"`, and conditionally attaches one program; `bench_uprobe_format__default_fprintf()` tracks baseline and previous results across invocations; `bench_uprobe()` performs timing.
- Dependencies: optional `HAVE_BPF_SKEL`, libbpf BPF skeleton/link API, perf bench formatting, time constants from kernel headers.
- Integration role: `perf bench uprobe <variant>` under the uprobe benchmark collection; specifically tests system-wide uprobes on `libc.so.6:usleep`.
- Risks: `binary_path` is hardcoded to `"libc.so.6"`, so resolution depends on loader/libbpf behavior; if BPF skeleton support is absent, setup becomes a no-op and non-baseline variants silently run as baseline-like timing; baseline/previous deltas are static state shared across calls within one process.
- Study notes: useful for understanding how perf’s bench code conditionally compiles around BPF skeleton availability without changing the CLI surface.

## `sources/bpf-next/tools/perf/builtin-annotate.c`
- Purpose: implements `perf annotate`, processing `perf.data`, resolving symbols/DSOs, building histograms, and rendering annotated assembly/source or data-type views.
- Important symbols/config: `struct perf_annotate` carries UI mode, filtering, CPU bitmap, branch-stack/data-type toggles; `process_sample_event()` resolves samples then feeds `evsel__add_sample()`; branch-aware flow uses `process_branch_stack()` and `process_branch_callback()`; `hists__find_annotations()` drives TUI/stdio/GTK rendering; `cmd_annotate()` parses a large option surface and wires `perf_tool` callbacks.
- Dependencies: broad perf core stack: session/event/evsel/hists/symbol/machine/annotate modules, optional GTK/SLang/libdw/libtraceevent, dynamic `dlsym()` hooks for GTK annotate functions.
- Integration role: one of perf’s major analysis commands; turns processed sample data into per-symbol annotated views and supports event groups, branch stack enrichment, instruction tracing synthesis, and data-type profiling.
- Risks: symbol filtering can delete symbols from a DSO RB tree in `evsel__add_sample()`, which is effective but intrusive; many behaviors depend on optional build flags and runtime UI mode; cleanup intentionally skips `perf_session__delete()` in non-debug builds to reduce exit time, so lifetime assumptions differ by build type.
- Study notes: the code is a good reference for perf command setup patterns: parse options, initialize annotation/symbol subsystems, configure a `perf_tool`, create `perf_session`, process events, then post-process hists for UI.

## `sources/bpf-next/tools/perf/builtin-bench.c`
- Purpose: top-level dispatcher for `perf bench`, defining collections/subcommands and shared formatting/repeat options.
- Important symbols/config: `struct bench`, `struct collection`; benchmark tables such as `sched_benchmarks`, `internals_benchmarks`, `uprobe_benchmarks`; globals `bench_format` and `bench_repeat`; `bench_str2int()` maps `default|simple`; `run_bench()` renames the task via `prctl(PR_SET_NAME)` and invokes the chosen function; `cmd_bench()` parses common options and dispatches collection/benchmark/all.
- Dependencies: parse-options, `bench/bench.h`, locale setup, `zalloc`, `prctl`.
- Integration role: central registry tying individual benchmark implementation files into the CLI.
- Risks: `bench_repeat` is parsed and validated here but individual benchmark files shown do not consume it directly, so repeat behavior depends on implementations elsewhere; `"all"` entries rely on `fn == NULL` sentinel handling.
- Study notes: adding a new benchmark is table-driven: define `bench_<name>()`, add an entry to the relevant collection, and optionally expose the collection in `collections[]`.

## `sources/bpf-next/tools/perf/builtin-buildid-cache.c`
- Purpose: manages perf’s build-id cache: add/remove/update/list/purge cached DSOs and kernel kcore snapshots, and report missing cache entries for a perf session.
- Important symbols/config: kcore helpers `build_id_cache__kcore_buildid`, `build_id_cache__kcore_existing`, `build_id_cache__add_kcore`; file operations `build_id_cache__add_file/remove_file/update_file`; purge/list/report helpers; `perf_buildid_cache_config()` handles `buildid-cache.debuginfod`; `cmd_buildid_cache()` parses mutually interacting maintenance options.
- Dependencies: build-id cache subsystem, `nsinfo` mount-namespace switching, perf session/symbol/env utilities, strlists, proc/kallsyms/module comparison helpers, optional debuginfod configuration.
- Integration role: maintenance command for populating and validating the cache used by later symbol resolution and debug artifact lookup.
- Risks: many operations continue on per-item failures with warnings rather than hard-stop; kcore snapshot directory cleanup on failure is best-effort; namespace-sensitive build-id reads depend on correct `nsinfo__mountns_enter/exit` pairing.
- Study notes: kcore handling is distinct from normal ELF caching: it keys by synthesized kernel build-id and also tries to deduplicate based on module list plus kallsyms relocation identity.

## `sources/bpf-next/tools/perf/builtin-buildid-list.c`
- Purpose: lists build IDs from ELF files, current kernel maps, or perf data files.
- Important symbols: `buildid__map_cb()` prints build-id plus map address range and DSO name; `buildid__show_kernel_maps()` enumerates kernel maps on a host machine; `perf_session__list_build_ids()` first tries to treat input as an ELF file, otherwise opens a perf session and optionally marks DSOs with hits before printing build IDs.
- Dependencies: build-id, DSO/map/session/symbol/data helpers, pager, zstd init for compressed data, perf header feature checks.
- Integration role: inspection/diagnostic command for understanding what binaries/modules a perf recording references.
- Risks: with AUXTRACE present, `with_hits` is forcibly disabled to avoid expensive decode, which changes semantics; output completeness may degrade if zstd init fails; command silently falls back from ELF mode to perf-data mode.
- Study notes: `with_hits` filtering is implemented by processing events only when necessary and by `dso__skip_buildid()` during DSO printing.

## `sources/bpf-next/tools/perf/builtin-c2c.c`
- Purpose: implements `perf c2c record/report`, including memory-event recording setup and an extensive cacheline-sharing analysis/reporting pipeline.
- Important symbols/config: global `struct perf_c2c c2c`; custom histogram entry `struct c2c_hist_entry` embeds `struct hist_entry` plus c2c stats, CPU/node bitmaps, per-node stats, and nested per-cacheline hists; `process_sample_event()` resolves callchains and memory info, decodes c2c stats, aggregates at both global-cacheline and per-cacheline levels; large `c2c_dimension`/`c2c_fmt` system defines sortable/renderable report columns; `perf_c2c__report()` sets display/coalesce policies, processes session events, resorts hists, and renders stdio or TUI.
- Dependencies: wide perf analysis stack including mem-events, mem-info, mem2node, hist/sort/ui/browser/annotation subsystems, callchain support, NUMA topology from perf env, optional SLang UI.
- Integration role: specialized analysis command for cache-to-cache contention and false sharing, plus a recorder that constructs the right `perf record` argv for memory events.
- Risks: very stateful global configuration; many behaviors pivot on architecture, build flags, and recorded sample types; memory ownership is complex due to nested hist structures and custom alloc/free ops; several custom sort/output strings are composed dynamically and any unsupported token becomes runtime failure.
- Study notes: this file is effectively its own reporting framework layered on perf’s hists APIs; the `dimensions[]` table and `hpp_list__parse()` are the key entry points for understanding report layout composition.

## `sources/bpf-next/tools/perf/builtin-check.c`
- Purpose: provides `perf check feature`, reporting whether specific build-time features are compiled into the current perf binary.
- Important symbols/config: `supported_features[]` maps friendly names and build macros to `is_builtin` flags and optional deprecation tips; `feature_status__printf()` renders colored `[ on ]` / `[ OFF ]`; `has_support()` matches either feature name or macro string; `subcommand_feature()` parses comma-separated feature lists and returns success only if all are enabled.
- Dependencies: compile-time feature macros from the build, parse-options subcommand helper, color/debug utilities.
- Integration role: lightweight CLI introspection for scripting or user diagnostics.
- Risks: result is purely build-time, not runtime capability; unknown features return false and print guidance; `check_usage[0]` is dynamically managed by `parse_options_subcommand`, so manual free at the end matters.
- Study notes: feature aliases intentionally include both human names and raw `HAVE_*` macro identifiers.

## `sources/bpf-next/tools/perf/builtin-config.c`
- Purpose: reads, lists, queries, and rewrites perf config files, targeting either user or system scope.
- Important symbols/config: `use_system_config`, `use_user_config`; `ACTION_LIST`; `set_config()` rewrites a config file from an in-memory `perf_config_set`; `show_spec_config()` and `show_config()` print queried/all entries; `parse_config_arg()` validates `section.name[=value]`; `perf_config__set_variable()` is a reusable setter helper; `cmd_config()` implements CLI behavior.
- Dependencies: perf config set API, cache path helpers, parse-options, debug/string helpers.
- Integration role: simple config editor/viewer for `.perfconfig` or system perf config.
- Risks: `set_config()` rewrites the whole target file and emits only entries with values; when not using `--system`, system-derived entries are filtered on write, which can change effective config layering; parser only accepts dotted keys and simple `=` splitting.
- Study notes: config scope selection is exclusive, and absent explicit scope defaults to the user config path under `$HOME`.

## `sources/bpf-next/tools/perf/builtin-daemon.c`
- Purpose: implements `perf daemon`, a controller that starts/stops/reconfigures long-lived `perf record` sessions defined in config, with a Unix socket control plane and per-session FIFO control/ack channels.
- Important symbols/config: `struct daemon_session` tracks `name`, `run`, `pid`, `state`, `base`; `struct daemon` tracks config/base paths, sessions, control/output handles, and signalfd; `server_config()` / `session_config()` parse `session-<name>.run` and `daemon.base`; `daemon_session__run()` forks and execs `perf record --control=fifo:control,ack`; `daemon__reconfig()` applies config deltas; `setup_server_socket()` and `send_cmd()` implement client/server command transport; `__cmd_start/signal/stop/ping()` expose subcommands.
- Dependencies: Unix sockets, FIFOs, inotify, signalfd, fork/exec/wait, config loading, fdarray polling helpers, filesystem/path utilities.
- Integration role: orchestration layer for persistent recording services managed through perf config rather than ad hoc shell scripts.
- Risks: heavy global mutable state via `__daemon`; session command execution uses `argv_split()` on a composed shell-like string rather than direct structured argv construction; several kill/wait loops are timeout-based escalation chains; typos in log strings (`ruining session`, `exciting`) suggest less-polished operator-facing paths but not logic issues.
- Study notes: config reload is directory-watch based (`IN_CLOSE_WRITE` on the config file’s directory), not direct file watch, and sessions absent from new config are marked `KILL` then removed.

## `sources/bpf-next/tools/perf/builtin-data.c`
- Purpose: implements `perf data convert`, converting perf data into JSON or, when built with support, CTF.
- Important symbols/config: `to_json`, `to_ctf`, `struct perf_data_convert_opts opts`; `cmd_data_convert()` parses options, enforces exactly one output format, and calls `bt_convert__perf2json()` or `bt_convert__perf2ctf()`; `cmd_data()` is a small subcommand dispatcher currently exposing only `convert`.
- Dependencies: parse-options subcommand support, `data-convert.h`, optional libbabeltrace/libtraceevent build flags.
- Integration role: bridge from perf’s native data format to external analysis/trace ecosystems.
- Risks: `data_options` is reused in both top-level and subcommand parsing, so option handling is centralized but slightly non-obvious; CTF path is compile-time gated and otherwise only emits an explanatory error.
- Study notes: `opts.all` and `opts.time_str` indicate conversion can be filtered to subsets of events/time ranges without changing the main dispatch logic.
