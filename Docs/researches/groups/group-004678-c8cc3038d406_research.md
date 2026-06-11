## `sources/bpf-next/tools/thermal/tmon/tmon.c`
- Purpose: `tmon` entrypoint. Parses CLI, requires root, initializes syslog/TUI/thermal controller, spawns the input thread, and runs the periodic sample/control loop.
- Important symbols/config: global knobs like `ticktime`, `no_control`, `target_temp_user`, `ctrl_cdev`, `target_thermal_zone`, `tmon_exit`; logging via `TMON_LOG_FILE`; `start_daemon_mode()` daemonizes and disables TUI.
- Dependencies/integration: drives external thermal/TUI subsystems through `probe_thermal_sysfs()`, `update_thermal_data()`, `controller_handler()`, `handle_tui_events()`, `set_ctrl_state()`, and ncurses lifecycle calls.
- Risks/study notes: `opts[]` omits long option `zone` even though `-z` exists in `getopt_long`; `tmon_cleanup()` always exits with status `1`; `SIGKILL` case in handler is unreachable; `ticktime` is `unsigned long` but parsed with `strtod`; daemon mode closes stdio after a fixed `sleep(10)`.

## `sources/bpf-next/tools/thermal/tmon/tmon.h`
- Purpose: shared ABI for TMON data structures, globals, limits, and cross-file function prototypes.
- Important symbols/config: fixed maxima like `MAX_NR_TZONE`, `MAX_NR_CDEV`, `MAX_NR_TRIP`; sysfs/log constants `THERMAL_SYSFS`, `TMON_LOG_FILE`; controller structs `pid_params`, `thermal_data_record`, `tz_info`, `cdev_info`, `tmon_platform_data`.
- Dependencies/integration: ties `tmon.c`, `tui.c`, controller code, and sysfs probing together via extern globals (`ptdata`, `trec`, `p_param`, `tmon_log`, `input_lock`, etc.).
- Risks/study notes: many fixed-size arrays and bitmaps imply hard caps and possible truncation; several globals make lifecycle/concurrency tightly coupled across translation units.

## `sources/bpf-next/tools/thermal/tmon/tui.c`
- Purpose: ncurses/panel-based TUI for thermal zones, cooling devices, tunables, and live control state.
- Important symbols/config: windows/panels (`title_bar_window`, `cooling_device_window`, `dialogue_panel`), `tui_disabled`, status slots, `diag_dev_rows()`, event loop `handle_tui_events()`.
- Dependencies/integration: reads shared thermal model from `ptdata`, `trec`, `p_param`, `target_thermal_zone`, `ctrl_cdev`; writes control changes through `sysfs_set_ulong()` and updates shared `dialogue_on`/`tmon_exit`.
- Risks/study notes: UI thread uses ncurses concurrently with main loop under only partial locking; `draw_hbar()` hardcodes the closing bracket position with `MAX_DISP_TEMP+TDATA_LEFT`; formatting/layout assumes modest counts and terminal geometry; `%C` formatting in dialogue text is non-portable/dated.

## `sources/bpf-next/tools/time/udelay_test.sh`
- Purpose: shell test harness for the kernel `udelay_test` debugfs interface, sweeping delay values and capturing pass/fail output.
- Important symbols/config: `MODULE_NAME=udelay_test`, `UDELAY_PATH=/sys/kernel/debug/udelay_test`, `setup/test_one/cleanup`, `trap cleanup EXIT`.
- Dependencies/integration: requires `/sbin/modprobe`, debugfs, and the kernel module exposing `udelay_test`.
- Risks/study notes: `retcode` is only set on failure, so `exit $retcode` can inherit the previous command status when no failures occur; the script assumes root/debugfs access and does not validate module/debugfs availability before the loops.

## `sources/bpf-next/tools/tracing/Makefile`
- Purpose: top-level build/install/clean dispatcher for tracing tools.
- Important symbols/config: targets `latency` and `rtla`; `$(call descend,...)` into subdirectories; includes `../scripts/Makefile.include`.
- Dependencies/integration: delegates all real build logic to `tools/tracing/latency` and `tools/tracing/rtla`.
- Risks/study notes: very thin wrapper; behavior depends almost entirely on the shared kernel tools build macros and subdir makefiles.

## `sources/bpf-next/tools/tracing/latency/Makefile`
- Purpose: builds and installs the `latency-collector` userspace binary.
- Important symbols/config: computes `srctree`/`OUTPUT`, exports toolchain vars, feature-tests `libtraceevent` and `libtracefs`, links `latency-collector` from `latency-collector-in.o`.
- Dependencies/integration: uses kernel `tools/build/Makefile.include`, `Makefile.feature`, and `Makefile.config`; supports `install` into `/usr/bin`.
- Risks/study notes: build is feature-gated at make time; the generated `Makefile.config` and shared kernel tooling are required for a successful non-clean target build.

## `sources/bpf-next/tools/tracing/latency/latency-collector.c`
- Purpose: latency tracing daemon that watches `tracing_max_latency` via inotify, optionally configures ftrace, and prints trace snapshots, with multi-threaded/randomized print scheduling to avoid systematic trace loss.
- Important symbols/config: tracer files `TR_MAXLAT/TR_THRESH/TR_CURRENT/TR_OPTIONS`; scheduling policy table; `print_state`, `queue`, `sleep_table`; CLI flags for tracer choice, threshold, scheduler, random sleep, threads, and custom trace files.
- Dependencies/integration: heavy use of `tracefs` for tracer discovery and sysfs file reads/writes; uses `inotify`, pthreads, scheduler APIs, and optionally preconfigured tracing when `--no-ftrace`/custom files are used.
- Risks/study notes: `printstate.cnt_mutex` is never initialized but is locked in `printstate_cnt_*()`; `get_time_in_future()` fails to update `tv_nsec` in the non-overflow case, which can skew timed waits; cleanup/restore logic is careful but complex, so this file is worth studying as a state machine around ftrace ownership and event loss.

## `sources/bpf-next/tools/tracing/rtla/Makefile`
- Purpose: builds the `rtla` tool, optional static binary, unit tests, examples, docs, and optional BPF skeleton artifacts.
- Important symbols/config: feature tests for `libtraceevent`, `libtracefs`, `libcpupower`, `libcheck`, `libbpf`, `clang-bpf-co-re`, `bpftool-skeletons`; conditional `BUILD_BPF_SKEL` rules for `timerlat.skel.h` and example/test BPF objects.
- Dependencies/integration: includes `Makefile.rtla` and `tests/unit/Makefile.unit`; `check` target runs Perl `prove` with `RTLA` and `BPFTOOL`.
- Risks/study notes: BPF support is optional and build-time detected; when disabled, stub artifacts/messages are generated instead of real skeletons or objects.

## `sources/bpf-next/tools/tracing/rtla/example/timerlat_bpf_action.c`
- Purpose: minimal sample BPF action program for timerlat threshold handling.
- Important symbols/config: tracepoint program `SEC("tp/timerlat_action") action_handler`, `preserve_access_index` event struct, `bpf_printk()` of `timer_latency`.
- Dependencies/integration: intended to be loaded by rtla through the BPF action map/tail-call mechanism in timerlat BPF mode.
- Risks/study notes: sample only logs to the BPF trace pipe; its event struct layout must stay compatible with the kernel-side timerlat action tracepoint ABI.

## `sources/bpf-next/tools/tracing/rtla/example/timerlat_load.py`
- Purpose: example userspace workload that consumes the timerlat userspace FD and creates blocking I/O work so rtla can measure end-to-end response latency.
- Important symbols/config: positional `cpu`, optional FIFO `--prio`, opens `/sys/kernel/tracing/osnoise/per_cpu/cpuX/timerlat_fd` and `/dev/full`, loops on `timerlat_fd.read(1)` then `data_fd.read(20 * 1024 * 1024)`.
- Dependencies/integration: requires rtla/timerlat running with `-U` and permission to set affinity/scheduler.
- Risks/study notes: intentionally simple and blocking; all failure handling is userspace-side only, and it assumes the timerlat FD interface exists on the selected CPU.

## `sources/bpf-next/tools/tracing/rtla/src/actions.c`
- Purpose: parses and executes rtla threshold/end actions: save trace, send signal, run shell command, or continue tracing.
- Important symbols/config: dynamic `struct actions` list, `actions_parse()` DSL (`trace`, `signal`, `shell`, `continue`), `actions_perform()` execution loop.
- Dependencies/integration: uses `save_trace_to_file()`, `strtoi()`, `strncmp_static()`, and shared `tracefs_instance` plumbing via `trace_output_inst`.
- Risks/study notes: `ACTION_SHELL` executes arbitrary `system()` commands; `actions_init()` relies on callers providing zeroed storage for `present[]`; `continue` short-circuits action execution by setting `continue_flag` and returning.

## `sources/bpf-next/tools/tracing/rtla/src/actions.h`
- Purpose: type definitions and public API for rtla action handling.
- Important symbols/config: `enum action_type`, tagged-union `struct action`, growable `struct actions`, `for_each_action` iterator macro.
- Dependencies/integration: exposes `tracefs_instance *trace_output_inst` as the external dependency needed by trace-saving actions.
- Risks/study notes: union fields are type-dependent and require disciplined initialization; `present[]` is used as a coarse feature bitmap by higher-level flow.

## `sources/bpf-next/tools/tracing/rtla/src/common.c`
- Purpose: shared rtla runtime: signal handling, common CLI parsing, shared config application, threshold action handling, and generic tool execution loops.
- Important symbols/config: globals `trace_inst`, `stop_tracing`, `nr_cpus`; `common_parse_options()`, `common_apply_config()`, `run_tool()`, `top_main_loop()`, `hist_main_loop()`, `common_usage()`.
- Dependencies/integration: sits between tool-specific ops (`tool_ops`) and lower-level tracing/context helpers like `enable_tracer_by_name()`, `trace_instance_start()`, `tracefs_iterate_raw_events()`, user workload dispatch, and action execution.
- Risks/study notes: `run_tool()` unconditionally calls `trace_events_destroy(&tool->record->trace, ...)`, which is a visible null-dereference risk when `tool->record` was never allocated; `common_threshold_handler()` ignores `actions_perform()` return value; signal handling uses simple `signal()` semantics.

## `sources/bpf-next/tools/tracing/rtla/src/common.h`
- Purpose: shared declarations for rtla/osnoise/timerlat tools and their runtime/config structures.
- Important symbols/config: `osnoise_context`, `common_params`, `osnoise_tool`, `tool_ops`, `should_continue_tracing()`, monitored-CPU iteration macro.
- Dependencies/integration: central contract tying action handling, trace helpers, user workload support, and tool-specific ops together.
- Risks/study notes: structure is broad and cross-cutting; many fields are interpreted differently by different tools, so follow usage sites carefully rather than assuming all fields are always meaningful.

## `sources/bpf-next/tools/tracing/rtla/src/osnoise.c`
- Purpose: implements osnoise context management, tracefs/sysfs config read/write/restore, tracer startup, and command dispatch for `osnoise` and `hwnoise`.
- Important symbols/config: context refcount/flags, getters/setters for `osnoise/*` knobs, option toggles like `OSNOISE_IRQ_DISABLE` and `OSNOISE_WORKLOAD`, `osnoise_init_tool()`, `osnoise_enable()`, `osnoise_main()`.
- Dependencies/integration: uses `tracefs_instance_file_read/write`, event enablement, `trace_instance_init/destroy`, and common runtime from `common.c`.
- Risks/study notes: restore discipline is a major concern here; `osnoise_set_runtime_period()` does not explicitly validate `runtime <= new period` when both values are provided before writing, so invalid combinations may partially apply/fail in kernel-facing writes.

## `sources/bpf-next/tools/tracing/rtla/src/osnoise.h`
- Purpose: osnoise-specific public API and parameter types.
- Important symbols/config: `enum osnoise_mode`, `struct osnoise_params`, init-value sentinels `OSNOISE_OPTION_INIT_VAL` and `OSNOISE_TIME_INIT_VAL`, exported tool-op instances.
- Dependencies/integration: extends `common_params` with osnoise runtime/period/threshold fields and exposes core lifecycle/config functions to other rtla code.
- Risks/study notes: sentinel values are semantically overloaded as both “unset” and “error,” which is convenient but easy to misuse when adding new callers.

## `sources/bpf-next/tools/tracing/rtla/src/osnoise_hist.c`
- Purpose: histogram mode for osnoise, using tracefs histogram support plus userspace aggregation/printing.
- Important symbols/config: `osnoise_hist_data`, per-CPU bucket arrays, tracefs histogram object on `osnoise:sample_threshold`, CLI knobs for bucket size, entries, headers, summaries, and threshold actions.
- Dependencies/integration: builds on `osnoise_apply_config()`, `hist_main_loop()`, `tracefs_hist_*()` APIs, and shared action/event parsing.
- Risks/study notes: output is derived from parsed histogram text, not a structured API; `--trace` adds a threshold trace-output action, so trace saving is tied to stop conditions rather than ordinary completion.

## `sources/bpf-next/tools/tracing/rtla/src/osnoise_top.c`
- Purpose: “top” view for osnoise/hwnoise, aggregating per-CPU runtime/noise/sample/counter statistics from live tracer events.
- Important symbols/config: `osnoise_top_handler()` for `ftrace:osnoise`, per-CPU `osnoise_top_cpu`, pretty terminal output, HW-noise mode using `MODE_HWNOISE`.
- Dependencies/integration: registered as a `tool_ops` implementation; relies on common loops and osnoise config helpers, and on `tep_register_event_handler()` for event decoding.
- Risks/study notes: CPU availability percentage is computed from accumulated runtime/noise and printed as fixed-point; pretty output depends on TTY detection and terminal-clear escape sequences.

## `sources/bpf-next/tools/tracing/rtla/src/rtla.c`
- Purpose: top-level command dispatcher for the `rtla` binary.
- Important symbols/config: `run_command()` recognizes `osnoise`, `hwnoise`, and `timerlat`; `rtla_usage()` prints versioned command help.
- Dependencies/integration: delegates immediately into the command-specific `*_main()` functions, which are expected to `exit()`.
- Risks/study notes: intentionally thin; alias-style invocation is supported by trying command dispatch starting at `argv[0]` before normal subcommand parsing.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat.bpf.c`
- Purpose: kernel-side BPF program for timerlat histogram/summary collection and threshold-triggered stop signaling.
- Important symbols/config: per-CPU hist maps `hist_irq/thread/user`, summary maps, single-value `stop_tracing`, ring buffer `signal_stop_tracing`, program-array `bpf_action`, RO-data params (`bucket_size`, `entries`, thresholds, `aa_only`).
- Dependencies/integration: attached to `tp/osnoise/timerlat_sample`; userspace reads maps and ring buffer via `timerlat_bpf.c`; optional tail-call action is loaded from a separate BPF program.
- Risks/study notes: summary updates are skipped entirely in `aa_only`; bucket overflow increments summary overflow but does not record into hist; ring-buffer map is declared with `max_entries = 1`, which is unusual for `BPF_MAP_TYPE_RINGBUF` and worth verifying against kernel/libbpf expectations.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat.c`
- Purpose: timerlat tool integration layer selecting BPF vs tracefs mode, applying timerlat-specific config, enabling auxiliary analysis/record instances, and dispatching submodes.
- Important symbols/config: `timerlat_apply_config()`, `timerlat_enable()`, `timerlat_analyze()`, `timerlat_free()`, `DEFAULT_TIMERLAT_PERIOD`, `TRACING_MODE_*`, optional `RTLA_NO_BPF`.
- Dependencies/integration: uses osnoise config setters, BPF helpers (`timerlat_bpf_*`), auto-analysis (`timerlat_aa_*`), CPU DMA latency, and optional libcpupower idle-state control.
- Risks/study notes: mode fallback logic is here, but full mode selection details are spread across unseen parse code; BPF action programs are explicitly rejected in tracefs-only mode; root/kernel capability requirements are enforced indirectly through the subsystems it touches.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat.h`
- Purpose: timerlat-specific public types and function declarations.
- Important symbols/config: `enum timerlat_tracing_mode`, `struct timerlat_params` extending `common_params` with timer period, stack printing, DMA latency, idle-state, BPF action program, and stack format.
- Dependencies/integration: included by timerlat, BPF, and auto-analysis code paths.
- Risks/study notes: comments define three tracing modes, but visible implementation details are split across multiple files, so behavior should be followed through call sites rather than inferred from the enum alone.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_aa.c`
- Purpose: timerlat auto-analysis engine that correlates timerlat, osnoise, sched, workqueue, and stack events to explain stop-triggering latencies.
- Important symbols/config: singleton context `__timerlat_aa_ctx`, per-CPU `timerlat_aa_data`, handlers for IRQ/thread latency, NMI/IRQ/softirq/thread noise, kernel stack, sched switch, and kworker execution; `timerlat_auto_analysis()` prints the diagnosis.
- Dependencies/integration: consumes trace data through registered `tep` handlers on a dedicated `tool->aa` trace instance; invoked from `timerlat_analyze()` after tracing stops.
- Risks/study notes: global singleton design means one active AA context at a time; several `strncpy()` copies may leave non-NUL-terminated names when source strings are long; destroy path frees data but does not visibly clear the global pointer.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_aa.h`
- Purpose: small public interface for timerlat auto-analysis lifecycle and execution.
- Important symbols/config: `timerlat_aa_init()`, `timerlat_aa_destroy()`, `timerlat_auto_analysis()`.
- Dependencies/integration: used by `timerlat.c`; relies on types declared elsewhere (`struct osnoise_tool`, `enum stack_format`).
- Risks/study notes: header is intentionally minimal; most semantics are encoded in the implementation and in the `timerlat_params` fields that control AA behavior.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_bpf.c`
- Purpose: userspace libbpf wrapper for loading, configuring, attaching, querying, and destroying the timerlat BPF program, plus loading an optional BPF action program.
- Important symbols/config: global skeleton pointer `bpf`, optional action-program objects `obj/prog`, map readers `timerlat_bpf_get_hist_value()` / `timerlat_bpf_get_summary_value()`, ring-buffer wait `timerlat_bpf_wait()`.
- Dependencies/integration: compiled only with `HAVE_BPF_SKEL`; depends on generated `timerlat.skel.h` and libbpf APIs, and is called from timerlat mode/config/runtime code.
- Risks/study notes: `timerlat_bpf_wait()` recreates the ring buffer each call; summary/hist readers expect caller-provided buffers sized for `nr_cpus`; action-program loading hardcodes the function name `action_handler`.

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_bpf.h`
- Purpose: shared BPF-facing constants and conditional userspace API surface for timerlat BPF support.
- Important symbols/config: `enum summary_field`; real declarations under `HAVE_BPF_SKEL`; stub inline fallbacks returning failure when BPF skeleton support is absent.
- Dependencies/integration: included by both BPF C code (`__bpf__` path) and normal userspace timerlat code.
- Risks/study notes: the stubbed interface makes feature probing easy (`have_libbpf_support()`), but callers must handle the “compiled without BPF” path explicitly.
