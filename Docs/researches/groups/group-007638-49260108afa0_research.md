## `sources/sysprof/src/preload/sysprof-speedtrack-collector.c`
- Purpose: `LD_PRELOAD`-style interceptor that wraps selected libc/GLib calls (`open`, `close`, `fsync`, `fdatasync`, `msync`, `read`, `write`, `sync`, `syncfs`, `g_main_context_iteration`) and emits Sysprof marks/samples tagged as `"speedtrack"`.
- Important symbols: `is_capturing()` limits collection to the main thread (`tid == pid`) and avoids recursion via thread-local `rec_guard`; `hook_func()` lazily resolves real symbols with `dlsym(RTLD_NEXT, ...)` and initializes backtrace capture once.
- Dependencies: glib (`GMainContext`, `GRecMutex`, formatting helpers), libc/syscall APIs, `sysprof-capture.h`, and local `backtrace-helper.h`.
- Integration role: used by spawned profiled processes through preload injection; records wall-clock duration and a backtrace around I/O / main-loop operations so the capture can correlate stalls with code paths.
- Risks: `open()` always consumes a vararg `mode`, even when flags do not require one; hooks rely on symbol interposition semantics and `RTLD_NEXT`; capture is main-thread-only; marking `read`/`write` on hot paths may add overhead.
- Study notes: each wrapper follows the same template: set `rec_guard`, timestamp, call real function, `sysprof_collector_sample()`, then `sysprof_collector_mark()` with a formatted detail string.

## `sources/sysprof/src/preload/sysprof-tracer-collector.c`
- Purpose: function-entry/exit tracer for builds compiled with GCC instrumentation hooks, emitting Sysprof trace events on every function enter/exit.
- Important symbols: constructor `collector_init_ctor()` runs `backtrace_init()` and `sysprof_collector_init()` before instrumented code executes; `profile_func_enter()` / `profile_func_exit()` map to `__cyg_profile_func_enter/exit` off Apple.
- Dependencies: GLib, `sysprof-capture.h`, local backtrace helper, and constructor support from `gconstructor.h`.
- Integration role: preload/runtime support for very fine-grained tracing; instead of a dedicated frame type, it records stack-based trace events for later post-processing.
- Risks: instrumentation overhead can be extreme; these hook functions are marked `no_instrument_function` to avoid infinite recursion, so missing that attribute would be fatal.
- Study notes: implementation ignores `func`/`call_site` and just captures current backtrace state with a boolean for enter vs exit.

## `sources/sysprof/src/sysprof-agent/meson.build`
- Purpose: Meson target definition for the `sysprof-agent` executable and its generated D-Bus bindings.
- Important configuration: `gnome.gdbus_codegen()` turns `org.gnome.Sysprof.Agent.xml` into `ipc-agent` sources under namespace `Ipc`; executable links against `libsysprof_static_dep`; installs both binary and introspection XML.
- Dependencies: Meson GNOME module, static sysprof library.
- Integration role: build glue for a helper process that exposes a private D-Bus control surface.
- Risks: generated source ABI depends directly on the XML interface; namespace/interface prefix changes would ripple into `sysprof-agent.c`.
- Study notes: there are no extra `c_args`; build looks intentionally minimal.

## `sources/sysprof/src/sysprof-agent/org.gnome.Sysprof.Agent.xml`
- Purpose: D-Bus introspection schema for the agent control interface.
- Important symbols: methods `ForceExit` and `SendSignal(signum:int)`; signal `Log(message:string)`.
- Dependencies: consumed by `gdbus-codegen`, not hand-written bindings.
- Integration role: defines the IPC contract between controller and agent process.
- Risks: no explicit return values or richer error surface; callers must infer success from method completion or process state.
- Study notes: XML docs are brief but enough to generate strongly named C helpers like `ipc_agent_complete_send_signal()` and `ipc_agent_emit_log()`.

## `sources/sysprof/src/sysprof-agent/sysprof-agent.c`
- Purpose: command-line helper that sets up a profiling session, optionally spawns a subprocess, exposes D-Bus methods to control it, and writes a capture.
- Important symbols/config:
  - Global options control fd-based IPC, spawn environment, output path, and enabled instruments (`--cpu`, `--perf`, `--memprof`, `--tracefd`, `--scheduler`, bus monitors, power profile, etc.).
  - `IpcAgentImpl` subclasses `IpcAgentSkeleton`; handlers `handle_force_exit()` and `handle_send_signal()` forward control to the recorded subprocess.
  - `split_argv()` separates agent args from the command after `--`.
  - Async flow: `sysprof_profiler_record_async()` -> `sysprof_agent_record_cb()` -> `sysprof_recording_wait_async()` -> `sysprof_agent_wait_cb()`.
- Dependencies: GLib/GIO Unix streams, generated `ipc-agent.h`, `sysprof.h`, D-Bus, subprocess/spawn APIs.
- Integration role: remote-side execution wrapper for sysprof-controlled profiling sessions, likely used by IDE or privileged controller workflows.
- Risks:
  - `if (sub_argc >= 0)` is always true after initialization, so it always constructs a `SysprofSpawnable`, even with no command args.
  - `system_bus = g_bus_get_sync(..., NULL, NULL)` drops its `GError`, so `warn_error()` cannot report failures for that call.
  - `pty_fd` exists globally but is never populated in visible code.
- Study notes: agent mirrors much of `sysprof-cli` instrument setup, but adds private P2P D-Bus export and subprocess exit-status propagation.

## `sources/sysprof/src/sysprof-cat/meson.build`
- Purpose: Meson rule for building/installing `sysprof-cat`.
- Important configuration: single-source executable linked only with `libsysprof_static_dep` and `release_flags`.
- Integration role: lightweight utility target alongside the main GUI and CLI.
- Risks: no explicit `libdex` dependency here even though source includes `<libdex.h>`; that must be supplied transitively by `libsysprof_static_dep` or higher-level Meson setup.
- Study notes: intentionally small utility target.

## `sources/sysprof/src/sysprof-cat/sysprof-cat.c`
- Purpose: loads a Sysprof capture document and dumps a textual representation of document metadata, callgraph, marks, and counters.
- Important symbols/config:
  - Options: `--no-callgraph`, `--no-counters`, `--no-marks`, `--no-metadata`.
  - Uses `DexPromise`/`DexFuture` helpers to await async document loading and async callgraph construction inside `sysprof_cat_fiber()`.
  - `augment_cb()` populates per-node `Augment {size,total}` counts for callgraph printing.
- Dependencies: `libdex`, `sysprof.h`, private callgraph/symbol internals, GLib main loop and markup escaping.
- Integration role: inspection/debugging tool for `.syscap` contents without the GUI.
- Risks:
  - `dump_metadata()` checks `if (metadatas == 0)` instead of `n_metadatas == 0`, so the empty-metadata fast path is wrong.
  - `dump_counters()` prints `offset:` using `sysprof_document_counter_value_get_time()` again; likely intended a different accessor.
  - Printed symbol names in callgraph are not markup-escaped.
- Study notes: output is custom structured text, not JSON; all heavy operations are still async even though the tool presents synchronously.

## `sources/sysprof/src/sysprof-cli/meson.build`
- Purpose: Meson build for the installed `sysprof-cli` recorder tool.
- Important configuration: always links `libsysprof_static_dep`; conditionally links `polkit_agent_dep` and `libsystemd_dep`.
- Integration role: build-time feature gating for privilege escalation and service readiness notification.
- Risks: runtime behavior diverges materially by dependency presence (`HAVE_POLKIT_AGENT`, `HAVE_LIBSYSTEMD`).
- Study notes: no special compile args beyond `release_flags`.

## `sources/sysprof/src/sysprof-cli/sysprof-cli.c`
- Purpose: primary command-line recorder/merger for Sysprof captures.
- Important symbols/config:
  - Options cover recording target, spawn environment, output overwrite, instrument toggles, trace-fd injection, power profile, capture merging, custom buffer size, user-space unwinding stack size, debuginfod, and sysprofd privilege acquisition.
  - `merge_files()` concatenates multiple captures through `SysprofCaptureReader`/`Writer` and writes binary output to stdout.
  - `add_trace_fd()` creates spawnable trace FDs and immediately adds matching `sysprof_tracefd_consumer_new()` instruments.
  - Async record/wait callbacks mirror the agent flow.
- Dependencies: GLib, gettext, `libdex`, `sysprof.h`, optional polkit and systemd, private `_sysprof_write`.
- Integration role: end-user CLI front end for recording, spawning profiled commands, and postprocessing capture bundles.
- Risks:
  - `g_unix_signal_add(SIGINT, ..., main_loop)` is called before `main_loop` is initialized, then called again later; early handlers receive a null user datum.
  - merge path writes via temp file and `g_file_get_contents()`, so large merged captures are buffered in memory.
  - many features depend on preload/shared-object names built from `PACKAGE_LIBDIR` and `API_VERSION_S`.
- Study notes: `speedtrack` support is implemented by adding `libsysprof-speedtrack-*.so` to `LD_PRELOAD`; no direct logic here beyond spawnable setup.

## `sources/sysprof/src/sysprof-diff/meson.build`
- Purpose: Meson rule for experimental `sysprof-diff`.
- Important configuration: links `libsysprof_static_dep`, uses `release_flags`, and is explicitly `install: false`.
- Integration role: internal or developer-facing tool, not yet productized.
- Risks: non-installed status suggests unstable UX/API expectations.
- Study notes: comment confirms deferred product direction.

## `sources/sysprof/src/sysprof-diff/sysprof-diff.c`
- Purpose: compares callgraphs from two captures and prints a hierarchical before/after delta table.
- Important symbols:
  - `load_document()` / `load_callgraph()` wrap async sysprof APIs in `DexFuture`.
  - `Augment` and `augment_cb()` compute per-node self/total sample counts.
  - `diff()` recursively walks two child lists in lexical symbol-name order and prints `BEFORE | AFTER | CHANGE`.
- Dependencies: `libdex`, `sysprof.h`, private callgraph/symbol internals, GLib main loop.
- Integration role: analysis helper for regression/performance comparison between two runs.
- Risks:
  - `diff()` never advances `r_iter` after the equal-name branch, so matching nodes can cause incorrect traversal or infinite looping.
  - ordering assumes child lists are already sorted by symbol name.
- Study notes: tool compares counts only; it does not normalize by total samples or time.

## `sources/sysprof/src/sysprof-live-unwinder/main.c`
- Purpose: standalone translator from live perf-event streams into Sysprof capture records, with optional user-space DWARF unwinding from sampled stacks/registers.
- Important symbols/config:
  - `PerfSource` is a custom `GSource` wrapping one mmap’d perf ring buffer.
  - `handle_event()` translates perf record types into `SysprofLiveUnwinder` calls and capture log events.
  - `perf_source_prepare/check/dispatch/finalize()` implement high-priority event draining with `data_head/data_tail` fences and ring-wrap copying.
  - CLI options: repeated `--perf-fd=FD[:CPU]`, `--capture-fd`, `--event-fd`, `--kallsyms`, `--stack-size`.
- Dependencies: Linux perf ABI, atomics, mmap/rlimit, GLib Unix sources, `sysprof.h`, local live unwinder and perf-event private structs.
- Integration role: helper process used by sysprofd or tests to offload ring-buffer parsing and live unwind work from the controlling process.
- Risks:
  - `PERF_RECORD_MMAP2` build-id formatting uses `&build_id[len*2]` inside the loop, which writes each byte to the same end position instead of `i*2`.
  - parser assumes perf sample layout exactly matches local packed structs and `stack_size`.
  - only sampled events with adequate stack/register payload can benefit from live unwinding.
- Study notes: if no callchain is present, code synthesizes minimal kernel/user context markers so captures still get usable traces.

## `sources/sysprof/src/sysprof-live-unwinder/meson.build`
- Purpose: build/install definition for `sysprof-live-unwinder` and its tests.
- Important configuration: links `libsysprof_static_dep` plus `libdw`; installs executable into `pkglibexecdir`; enters `tests` subdir.
- Integration role: packages the unwinder as an internal helper binary rather than a standard user-facing executable path.
- Risks: hard dependency on `libdw` means this component is Linux/elfutils-oriented.
- Study notes: source set is small and clearly separated from GUI/CLI code.

## `sources/sysprof/src/sysprof-live-unwinder/sysprof-live-process.c`
- Purpose: per-process live unwind helper built on `elfutils` (`Dwfl`, `Elf`) and Linux `pidfd`/`/proc` state.
- Important symbols:
  - `SysprofLiveProcess` stores process identity, pidfd, root path, lazily built `Dwfl`, and attached executable `Elf`.
  - `SysprofUnwinder` plus thread callbacks implement one-thread synthetic unwinding from sampled registers/stack on x86/x86_64 only.
  - `sysprof_live_process_find_elf()` resolves module paths relative to `/proc/<pid>/root/...`.
  - `sysprof_live_process_add_map()` invalidates cached DWFL/ELF so mappings are re-read on next unwind.
- Dependencies: Linux pidfd/perf headers, elfutils (`libelf`, `libdwelf`, `libdwfl`), GLib, sysprof capture types.
- Integration role: backing engine for `SysprofLiveUnwinder` when upgrading raw sampled stacks into richer user-space traces.
- Risks:
  - architecture support is effectively x86/i386 only; all other targets return zero unwound frames.
  - `callbacks.debuginfo_path` is allocated as `char **`, but finalizer frees it with plain `g_free`, not deep free.
  - unwinding relies on exact register ordering assumptions from perf/x86 ABI.
- Study notes: unwinder falls back cleanly by returning 0 frames, allowing caller to keep original sampled addresses.

## `sources/sysprof/src/sysprof-live-unwinder/sysprof-live-process.h`
- Purpose: public local header for reference-counted live-process unwind objects.
- Important API: constructor/ref/unref, liveness query, map invalidation hook, `sysprof_live_process_unwind(...)`.
- Dependencies: GLib scalar types only in the header surface.
- Integration role: narrow abstraction boundary between the live-unwinder object and the DWARF/pidfd implementation.
- Risks: API exposes raw stack/register buffers and address arrays, so callers must respect architecture-specific contracts.
- Study notes: no GObject here; lifetime is manual via atomic refcount box helpers in the `.c` file.

## `sources/sysprof/src/sysprof-live-unwinder/sysprof-live-unwinder.c`
- Purpose: `GObject` that tracks live processes and emits capture records for process/map/sample events, optionally replacing user frames with live-unwound ones.
- Important symbols:
  - `live_pids_by_pid` hash table caches `SysprofLiveProcess` objects.
  - `sysprof_live_unwinder_find_pid()` lazily creates process state, captures `/proc/<pid>/mountinfo`, parses `/proc/<pid>/maps`, and writes initial map/process records into the capture.
  - `sysprof_live_unwinder_process_sampled_with_stack()` preserves non-user contexts, synthesizes `PERF_CONTEXT_USER` if needed, requests unwind, and only adopts the DWARF result if it is longer than the original chain.
- Dependencies: GLib/GObject, sysprof capture writer, local maps parser and live-process module.
- Integration role: high-level bridge from perf events to Sysprof capture semantics.
- Risks:
  - `closed` signal is declared but not emitted in visible code.
  - process discovery eagerly scans `/proc` at construction time, which can be expensive.
  - capture insertion of `/proc` files is best-effort and silently skips failures.
- Study notes: the design preserves raw callchains unless live unwinding demonstrably improves them.

## `sources/sysprof/src/sysprof-live-unwinder/sysprof-live-unwinder.h`
- Purpose: public local header for the `SysprofLiveUnwinder` GObject API.
- Important API: creation with capture writer and optional `kallsyms` FD, plus event ingestion methods for process discovery, exits, forks, mmaps, and sampled stacks.
- Dependencies: `sysprof.h`, GObject type macros.
- Integration role: stable façade consumed by `main.c` perf translator.
- Risks: caller must pass coherent event ordering and capture timestamps; object does not hide that complexity.
- Study notes: header is intentionally event-oriented rather than exposing lower-level unwind details.

## `sources/sysprof/src/sysprof-live-unwinder/tests/meson.build`
- Purpose: test build configuration for live-unwinder tests.
- Important configuration:
  - test env enables GLib debug friendliness and memory checks.
  - test binaries compile with assertions/cast checks enabled.
  - `BUILDDIR` is injected as a macro for locating the built helper binary.
  - current logic marks `test-live-unwinder` as `skip: true` on `x86`/`x86_64`.
- Dependencies: `libsysprof_static_dep`, optional polkit agent.
- Integration role: harness around the helper executable and privilege-sensitive perf setup.
- Risks: skip condition is surprising because unwind implementation itself is x86-focused; this effectively disables the visible test on those architectures.
- Study notes: tests are registered only when `skip` is false.

## `sources/sysprof/src/sysprof-live-unwinder/tests/test-live-unwinder.c`
- Purpose: integration test / exerciser that opens perf streams over D-Bus, spawns `sysprof-live-unwinder`, and waits for translation to finish.
- Important symbols/config:
  - `open_perf_stream()` builds a `perf_event_attr`, tries hardware sampling first, then degrades to `mmap`-without-`mmap2`, then software clock sampling.
  - Uses `org.gnome.Sysprof3.Service.PerfEventOpen` with FD passing.
  - `main_fiber()` assembles child argv/FD mapping, including optional `--kallsyms` and `--stack-size`.
- Dependencies: GIO D-Bus with Unix FD passing, `libdex`, sysprof perf-event helpers, optional polkit agent, Linux perf/x86 register headers.
- Integration role: validates end-to-end cooperation between system service, perf streams, and the unwinder subprocess.
- Risks:
  - test depends on system D-Bus service `org.gnome.Sysprof3`, authorization, and perf permissions, so it is environment-sensitive.
  - it writes to fixed `translated.syscap` in cwd.
- Study notes: not a narrow unit test; it is a privileged integration scenario.

## `sources/sysprof/src/sysprof/main.c`
- Purpose: GUI entry point for the `sysprof` application.
- Important symbols/config: initializes sysprof clock, ignores `SIGPIPE`, sets gettext locale, initializes `libdex`, eagerly creates the default dex thread-pool scheduler, then runs `SysprofApplication`.
- Dependencies: GTK, libdex, `sysprof-capture.h`, local `sysprof-application.h`.
- Integration role: top-level process bootstrap for the desktop application.
- Risks: minimal here; most behavior is delegated to `SysprofApplication`.
- Study notes: explicit scheduler setup suggests background async work is expected immediately in the GUI.

## `sources/sysprof/src/sysprof/meson.build`
- Purpose: Meson definition for the main GUI executable and embedded resources.
- Important configuration:
  - very large `sysprof_sources` list covering sections, charts, models, widgets, and application code.
  - `gnome.compile_resources()` compiles `sysprof.gresource.xml` from `resources/` into `sysprof-resources`.
  - links GTK4, libadwaita, libpanel, local tree/sysprof static deps, and optional `libm`.
- Integration role: central build manifest for the application frontend.
- Risks: static source list is long and easy to drift from actual files; dependency versions set ABI/UI baseline (`libadwaita >= 1.8.0`, `libpanel >= 1.4`).
- Study notes: this file reveals the GUI is broad and componentized, but not how those components behave.

## `sources/sysprof/src/sysprof/style.css`
- Purpose: GTK CSS styling for custom widgets and views in the Sysprof UI.
- Important rules:
  - styles `progresscell`, `callgraphview`, `timeruler`, `timescrubber`, `flamegraph`, `timespanlayer`, task popovers, and session filter rows.
  - relies heavily on theme variables such as `--accent-bg-color`, `--border-color`, `--warning-color`, `--error-color`.
  - uses custom widget element names like `symbol.process`, `symbol.context-switch`, `timecode`, `informative`.
- Dependencies: GTK CSS engine and custom widget CSS node naming from the C widgets.
- Integration role: presentation layer for profiler-specific controls and visualizations.
- Risks: selectors are tightly coupled to widget node names/classes; upstream GTK CSS behavior changes could affect rendering.
- Study notes: callgraph-specific pill backgrounds encode semantic categories visually.

## `sources/sysprof/src/sysprof/sysprof-animation.c`
- Purpose: reusable GObject animation engine for interpolating object properties over time, optionally synchronized to a `GdkFrameClock`.
- Important symbols/config:
  - `SysprofAnimation` stores target object, timing, tween list, frame-clock hooks, and optional completion notify.
  - Alpha/easing functions cover linear, quad, and cubic variants.
  - `Tween` stores property pspec and begin/end `GValue`s; numeric tween functions are generated by macro for scalar fundamentals.
  - `sysprof_object_animate[v|_full]()` offer varargs convenience APIs.
  - `sysprof_animation_calculate_duration()` derives a duration from physical monitor size and refresh rate.
- Dependencies: GObject/GTK/GDK, local `sysprof-frame-source.h`, GLib i18n.
- Integration role: shared UI infrastructure for smooth transitions in the GTK frontend.
- Risks:
  - only fundamental numeric types have interpolators; complex/object-valued properties just snap at offset `>= 1.0`.
  - `sysprof_animation_target_unrealize_cb()` has to carefully avoid disconnecting already-disposed frame-clock handlers.
  - varargs property collection uses `G_VALUE_COLLECT`, so caller type mismatches are runtime-critical.
- Study notes: if GTK animations are disabled, requested durations collapse to `0`, but the same machinery is still used.

## `sources/sysprof/src/sysprof/sysprof-animation.h`
- Purpose: public header for the animation subsystem.
- Important API: `SysprofAnimationMode` enum, lifecycle methods, property addition, varargs animation helpers, and duration heuristic helper.
- Dependencies: `gdk/gdk.h` for `GdkFrameClock` and `GdkMonitor`.
- Integration role: enables other GUI components to animate arbitrary GObject properties without owning frame scheduling code.
- Risks: varargs API is convenient but type-unsafe.
- Study notes: object type derives from `GInitiallyUnowned`, matching GTK-style floating refs.

## `sources/sysprof/src/sysprof/sysprof-application.c`
- Purpose: `AdwApplication` subclass implementing Sysprof’s command-line behavior, window lifecycle, actions, and about/help flows.
- Important symbols/config:
  - CLI options: `--greeter`, `--version`.
  - `activate()` creates/presents a greeter window; `open()` opens files via `sysprof_window_open()` using a default `SysprofRecordingTemplate`.
  - `command_line()` collects file args from remote invocations, optionally triggers `new-window`, otherwise activates.
  - actions: `"new-window"`, `"about"`, `"help"`, `"quit"`.
  - readable property `"descendant-menu"` proxies a menu model from GTK application resources.
- Dependencies: libadwaita/GTK, gettext, local greeter/window/template/credits headers.
- Integration role: primary application controller for the GUI shell.
- Risks: command-line flow assumes all non-option args are files; no validation beyond `GFile` creation is visible here.
- Study notes: localization setup is repeated here even though `main.c` already does it, likely to cover class initialization paths.

## `sources/sysprof/src/sysprof/sysprof-application.h`
- Purpose: public declaration for `SysprofApplication`.
- Important API: type macros, `SYSPROF_APPLICATION_DEFAULT`, constructor `sysprof_application_new()`.
- Dependencies: libadwaita base class.
- Integration role: small boundary between main entry point and application implementation.
- Risks: none evident in header.
- Study notes: no extra methods are exported beyond creation.

## `sources/sysprof/src/sysprof/sysprof-axis-private.h`
- Purpose: private extension of the abstract `SysprofAxis` type with class vfuncs and inline dispatch helpers.
- Important symbols:
  - instance data currently only stores `title`.
  - vfuncs: `get_min_value`, `normalize`, optional `is_pathological`.
  - inline wrappers `_sysprof_axis_get_min_value()`, `_sysprof_axis_normalize()`, `_sysprof_axis_is_pathological()`, plus `_sysprof_axis_emit_range_changed()`.
- Dependencies: public `sysprof-axis.h`.
- Integration role: internal polymorphic contract for chart/value-axis implementations.
- Risks: uses old-style `G_TYPE_INSTANCE_GET_CLASS` macro; callers must ensure subclasses implement required vfuncs.
- Study notes: pathological-axis detection is optional and defaults false.

## `sources/sysprof/src/sysprof/sysprof-axis.c`
- Purpose: base implementation for the abstract `SysprofAxis` class.
- Important symbols/config:
  - installs read/write explicit-notify `"title"` property.
  - emits `"range-changed"` signal via `_sysprof_axis_emit_range_changed()`.
  - default `normalize()` implementation returns `0.0`.
- Dependencies: GLib/GObject, math header, private axis header.
- Integration role: common base for chart axes elsewhere in the GUI.
- Risks: default `normalize()` silently flattening values to `0.0` could mask incomplete subclass implementations.
- Study notes: minimal base class; real numeric semantics must live in subclasses not shown here.

## `sources/sysprof/src/sysprof/sysprof-axis.h`
- Purpose: public header for the abstract `SysprofAxis`.
- Important API: type macros, title getter/setter, autoptr cleanup.
- Dependencies: GLib object system and `sysprof-capture.h`.
- Integration role: lightweight shared interface for UI/chart code.
- Risks: public surface is intentionally small; subclass-specific behavior is private-only.
- Study notes: there is no public normalize API; normalization is internal to the chart subsystem.

## `sources/sysprof/src/sysprof/sysprof-callgraph-view-private.h`
- Purpose: private structure/class declaration for a GTK widget that displays Sysprof callgraphs.
- Important symbols/config:
  - instance fields include current `SysprofDocument`, `SysprofCallgraph`, traceable models, three `GtkColumnView`s, sorters, filter, cancellable, reload source, and a set of view-mode booleans (`bottom_up`, `categorize_frames`, `hide_system_libraries`, `include_threads`, etc.).
  - class fields add `augment_size`, `augment_func`, and virtual `load()` / `unload()` hooks.
- Dependencies: libpanel, public `sysprof-callgraph-view.h`, GTK, Sysprof document/callgraph types.
- Integration role: core private state for one of the main analysis widgets in the GUI.
- Risks: many behavior switches are stored as bitfields with no visible invariants here; callgraph loading likely depends on consistent interaction among models/sorters/cancellable.
- Study notes: presence of both `traceables` and `utility_traceables/utility_summary` suggests the widget can present filtered or transformed callgraph data, not just a raw tree.
