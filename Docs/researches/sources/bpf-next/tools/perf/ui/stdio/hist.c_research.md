# Research: sources/bpf-next/tools/perf/ui/stdio/hist.c

Source group: `group-004544-bdbcccd70aed`
Grouped report: `Docs/researches/groups/group-004544-bdbcccd70aed_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/tools/perf/ui/browsers/hists.c`
Purpose: main TUI histogram browser for `perf report`/`perf top`/block views. It renders `struct hists` entries, headers, callchains, hierarchy mode, popup actions, filtering, annotation hooks, script launching, dump-to-file, and event-selection navigation.

Important symbols/configuration: `struct hist_browser`, `hist_browser__run`, `hist_browser__refresh`, `hist_browser__toggle_fold`, `hist_browser__update_percent_limit`, `evsel__hists_browse`, `evlist__tui_browse_hists`; behavior is heavily gated by globals such as `symbol_conf.*`, `callchain_param.*`, `verbose`, `sort__mode`, `sort_order`, `input_name`. It also installs colored HPP renderers via `hist_browser__init_hpp()`.

Dependencies/integration: depends on UI browser primitives (`ui_browser__*`), histogram/model types (`hist_entry`, `hists`, `evsel`, `thread`, `map_symbol`, `branch_info`), annotation/data-type tools, popup helpline/status, and scripting/sample-context helpers. It is the central TUI integration point between perf data structures and interactive browsing.

Risks: state is spread across `he_selection`, `selection`, `row_offset`, fold counts, `nr_*_entries`, and external globals, so off-by-one or stale-count bugs are easy; many codepaths allocate strings with `asprintf`; popup option arrays are fixed-size (`MAX_OPTIONS 16`); file switching scans only first 32 files; command/script execution paths build shell strings directly.

Study notes: separate mental models for standard vs hierarchy mode, and for callchain modes (`GRAPH_*`, `FLAT`, `FOLDED`). The folding/counting helpers and `ui_browser__hists_seek()` are the hardest parts because they synchronize tree structure with screen rows.

## `sources/bpf-next/tools/perf/ui/browsers/hists.h`
Purpose: public declaration of the histogram browser object used by the TUI browser code.

Important symbols/configuration: `struct hist_browser` embeds `struct ui_browser` plus current selection pointers, timer/env/filter state, row-count caches, and a title callback. Public entry points are `hist_browser__new`, `hist_browser__delete`, `hist_browser__run`, `hist_browser__init`.

Dependencies/integration: ties UI-layer code to `hists`, `hist_entry`, `map_symbol`, `perf_env`, `pstack`, and optional block-event context.

Risks: most fields are mutable runtime state rather than opaque internals, so callers can couple to implementation details.

Study notes: this header is small, but understanding each cached count field (`nr_non_filtered_entries`, `nr_hierarchy_entries`, `nr_callchain_rows`) is useful before reading `hists.c`.

## `sources/bpf-next/tools/perf/ui/browsers/map.c`
Purpose: simple TUI browser for symbols in a single `struct map`/DSO.

Important symbols/configuration: `struct map_browser`, `map_browser__write`, `map_browser__search`, `map_browser__run`, `map__browse`. Search supports address (`0x...`) or symbol name, but only when `verbose > 0`.

Dependencies/integration: consumes `map`, `dso`, and symbol RB-tree contents and renders them through generic `ui_browser` helpers.

Risks: `symbol__browser_index()` is explicitly “uber-kludgy”, depending on layout assumptions around `struct symbol` storage; search index caching only exists in verbose mode; width calculation is address-width based, so very long names still truncate.

Study notes: useful as a minimal example of a browser backed by an RB tree, much simpler than `hists.c`.

## `sources/bpf-next/tools/perf/ui/browsers/map.h`
Purpose: tiny public interface for the map browser.

Important symbols/configuration: declares `int map__browse(struct map *map);`.

Dependencies/integration: lets other UI modules open the symbol/map-details browser.

Risks: none in the header itself.

Study notes: this is the entry point used from histogram popup actions.

## `sources/bpf-next/tools/perf/ui/browsers/res_sample.c`
Purpose: popup workflow for browsing individual recorded samples by invoking `perf script` around a selected sample time range.

Important symbols/configuration: static `context_len` defaulting to `10ms`, `res_sample_config()` reading `samples.context`, `res_sample_init()`, and `res_sample_browse()`. Command generation varies by `enum rstype` (`A_NORMAL`, `A_ASM`, `A_SOURCE`) and `symbol_conf.inline_name`.

Dependencies/integration: depends on popup menus, timestamp formatting, `attr_to_script()`, `perf_exe()`, global `input_name`, and `run_script()`.

Risks: shell command is assembled as a single string piped into `less`; symbol/tid/cpu fields are interpolated directly; error handling is mostly allocation-failure based.

Study notes: this file is a bridge from UI selection to external scripting, not an in-process renderer.

## `sources/bpf-next/tools/perf/ui/browsers/scripts.c`
Purpose: discover runnable perf scripts, expose them in a popup, and execute them with context-sensitive arguments.

Important symbols/configuration: `attr_to_script()` derives extra `perf script -F` flags from event attributes; `scripts_config()` loads user-configured `scripts.*`; `find_scripts()` scans installed script directories and filters by event compatibility using `check_ev_match()`; `list_scripts()`, `run_script()`, and `script_browse()` drive execution.

Dependencies/integration: depends on `perf_session`, `perf_data`, `evlist`/`evsel`, current `input_name`, `symbol_conf.inline_name`, S-Lang TTY reset/re-init, and external script layout under `.../scripts/<lang>/`.

Risks: `run_script()` uses `system()`, so command construction is security-sensitive; `find_scripts()` has fixed limits (`SCRIPT_MAX_NO`, path/name lengths); `check_ev_match()` parses `*-record` files heuristically and may miss future syntax.

Study notes: important for understanding how UI “run script” actions turn perf metadata into script command lines.

## `sources/bpf-next/tools/perf/ui/gtk/annotate.c`
Purpose: GTK annotation viewer that displays disassembly/source lines for a symbol with overhead percentages.

Important symbols/configuration: column enum `ANN_COL__*`, helpers `perf_gtk__get_percent`, `perf_gtk__get_offset`, `perf_gtk__get_line`, and top-level `hist_entry__gtk_annotate`/`perf_gtk__show_annotations`. It supports event groups by concatenating per-member percentages.

Dependencies/integration: depends on annotation/disassembly infrastructure (`symbol__annotate`, `symbol__calc_percent`, `annotated_source__hist_entry`), GTK widgets (`GtkListStore`, `GtkTreeView`, notebook tabs), and the shared GTK context `pgctx`.

Risks: after populating the view it frees `notes->src->source` lines in place, so ownership assumptions matter; string buffers are fixed-size; GTK code assumes legacy GTK2 APIs.

Study notes: this is UI-only; the actual disassembly generation happens in util/annotation code elsewhere.

## `sources/bpf-next/tools/perf/ui/gtk/browser.c`
Purpose: GTK utility helpers shared by the browser front-end.

Important symbols/configuration: `perf_gtk__signal`, `perf_gtk__resize_window`, `perf_gtk__get_percent_color`, optional `perf_gtk__setup_info_bar`, and `perf_gtk__setup_statusbar`.

Dependencies/integration: depends on GTK widgets/screen geometry and shared `pgctx` fields.

Risks: signal handler calls UI teardown paths; resizing uses monitor geometry from the current GDK window.

Study notes: color thresholds come from `MIN_RED`/`MIN_GREEN` elsewhere; this file is basic GTK scaffolding.

## `sources/bpf-next/tools/perf/ui/gtk/gtk.h`
Purpose: GTK frontend interface and shared context definition.

Important symbols/configuration: `struct perf_gtk_context` stores main window/notebook plus optional info bar and status bar; declares lifecycle (`perf_gtk__init`, `perf_gtk__exit`, activate/deactivate context), helpline/progress/HPP init, and GTK histogram/annotation entry points.

Dependencies/integration: central header for all GTK UI files; conditionally supports `HAVE_GTK_INFO_BAR_SUPPORT`.

Risks: global `pgctx` makes the GTK frontend effectively singleton state.

Study notes: good map of the GTK surface area.

## `sources/bpf-next/tools/perf/ui/gtk/helpline.c`
Purpose: GTK implementation of the helpline/status messaging backend.

Important symbols/configuration: `gtk_helpline_pop`, `gtk_helpline_push`, `gtk_helpline_show`, and `perf_gtk__init_helpline()`. `gtk_helpline_show` accumulates partial messages until newline, then pushes only the first line.

Dependencies/integration: plugs into generic `helpline_fns` from `ui/helpline.*` and writes to GTK statusbar widgets in `pgctx`.

Risks: static `backlog` and shared global buffer mean non-reentrant behavior.

Study notes: mirrors the TUI helpline abstraction but with GTK statusbar semantics.

## `sources/bpf-next/tools/perf/ui/gtk/hists.c`
Purpose: GTK histogram browser rendering for standard and hierarchy views, including callchains.

Important symbols/configuration: GTK-specific HPP color callbacks via `perf_gtk__init_hpp`; callchain population helpers for flat/folded/graph modes; `perf_gtk__show_hists`, `perf_gtk__show_hierarchy`, and `evlist__gtk_browse_hists`.

Dependencies/integration: depends on `hists`/`hist_entry`, `callchain_param`, `symbol_conf`, `perf_hpp` format lists, GTK tree views/tree stores, and shared GTK context setup.

Risks: `MAX_COLUMNS` is fixed at 32; folded callchain construction uses repeated `asprintf`/free loops; symbol column detection is heuristic (“use last column for now”); hierarchy header composition duplicates logic from TUI/stdio paths.

Study notes: this is the GTK analogue of `browsers/hists.c` but without the same deep interactive state machine.

## `sources/bpf-next/tools/perf/ui/gtk/progress.c`
Purpose: GTK backend for the generic UI progress interface.

Important symbols/configuration: static `dialog`/`progress`, `gtk_ui_progress__update`, `gtk_ui_progress__finish`, and `gtk_ui_progress__init`. It lazily creates a small progress window and updates a fraction/text label.

Dependencies/integration: assigns `ui_progress__ops` for GTK mode.

Risks: singleton globals; manual `gtk_main_iteration()` assumes no main loop is running yet.

Study notes: very small adapter over `ui/progress.*`.

## `sources/bpf-next/tools/perf/ui/gtk/setup.c`
Purpose: initialize and tear down the GTK frontend.

Important symbols/configuration: `perf_gtk__init()` registers GTK error ops, helpline, progress, HPP color handlers, then calls `gtk_init_check`; `perf_gtk__exit()` unregisters and quits GTK main loop.

Dependencies/integration: used via dynamic loading from `ui/setup.c`.

Risks: partial init ordering matters; `perf_gtk__exit()` is a no-op if no active context exists.

Study notes: this is the single entry point resolved by `dlsym`.

## `sources/bpf-next/tools/perf/ui/gtk/util.c`
Purpose: GTK context management and GTK-specific error/warning implementations.

Important symbols/configuration: global `pgctx`; `perf_gtk__activate_context`, `perf_gtk__deactivate_context`, `perf_gtk__error`, info-bar or statusbar warning backends, and exported `perf_gtk_eops`.

Dependencies/integration: hooks into generic `perf_error__register` from `ui/util.c`; uses GTK dialogs/info bar/statusbar.

Risks: `perf_gtk__activate_context()` only initializes `main_window`, leaving other fields to be filled later; error/warning fall back to `stderr` if GTK context/allocation is unavailable.

Study notes: useful for seeing how nonfatal UI messaging is abstracted per frontend.

## `sources/bpf-next/tools/perf/ui/helpline.c`
Purpose: frontend-agnostic helpline dispatcher with no-op defaults.

Important symbols/configuration: global `ui_helpline__current`, default `struct ui_helpline`, `helpline_fns`, and wrappers `ui_helpline__pop/push/fpush/puts/printf/vshow`.

Dependencies/integration: GTK and TUI backends replace `helpline_fns` at init time.

Risks: `ui_helpline__vpush()` passes the same `va_list` to `vasprintf` and fallback `vfprintf`, which is generally unsafe after consumption unless copied.

Study notes: this is a classic strategy table; backend selection happens elsewhere.

## `sources/bpf-next/tools/perf/ui/helpline.h`
Purpose: public helpline abstraction.

Important symbols/configuration: `struct ui_helpline` with `pop/push/show` hooks; externs for `helpline_fns`, `ui_helpline__current`, and `ui_helpline__last_msg`; wrapper function declarations.

Dependencies/integration: shared by generic UI code and TUI/GTK implementations.

Risks: header exposes globals directly.

Study notes: pair with `ui/helpline.c` and backend files.

## `sources/bpf-next/tools/perf/ui/hist.c`
Purpose: core histogram formatting/printing library shared by TUI/GTK/stdio paths. It defines HPP formatters, sort logic, column widths, hierarchy header handling, and stdio histogram dumping with callchains.

Important symbols/configuration: `hpp__fmt`, `hpp__fmt_acc`, `hpp__fmt_mem_stat`, `perf_hpp__format[]`, `perf_hpp_list`, `perf_hpp__init`, `hists__sort_list_width`, `hists__fprintf`, `events_stats__fprintf`, plus many macro-generated color/entry/sort handlers. Behavior is driven by `symbol_conf.*`, `field_order`, `sort_order`, `perf_guest`, and `callchain_param`.

Dependencies/integration: sits between `hist_entry`/`hists` data and UI consumers; used by TUI/GTK HPP init code, stdio dumping, hierarchy formatting, and column-width reset paths.

Risks: many macro-generated functions hide control flow; format/width logic depends on global config and event-group pairing; hierarchy HPP duplication allocates cloned formats; callchain printing has multiple modes and print limits.

Study notes: this is the most important non-UI file in the subset. Start with `perf_hpp__format[]`, then `perf_hpp__init()`, then `hists__fprintf()`.

## `sources/bpf-next/tools/perf/ui/tui/helpline.c`
Purpose: S-Lang/TUI helpline backend.

Important symbols/configuration: `ui_helpline__last_msg`, `tui_helpline__set`, `tui_helpline__push`, `tui_helpline__show`, `tui_helpline_fns`, and `ui_helpline__init()`.

Dependencies/integration: writes to the last terminal row using S-Lang; synchronized with `ui__lock`.

Risks: static `backlog` and globals are shared state; only newline-terminated messages flush through `show()`.

Study notes: unlike GTK, `pop()` is effectively no-op and push overwrites the bottom line immediately.

## `sources/bpf-next/tools/perf/ui/tui/progress.c`
Purpose: TUI progress-bar backend.

Important symbols/configuration: `__tui_progress__init`, `get_title`, `tui_progress__update`, `tui_progress__finish`, and `tui_progress__init`. It draws a centered boxed progress bar with S-Lang.

Dependencies/integration: depends on `use_browser`, screen dimensions, `ui__lock`, `ui__refresh_dimensions`, and `ui_progress__ops`.

Risks: only active when browser mode is enabled; assumes terminal geometry and simple proportional bar math.

Study notes: complements generic throttling logic in `ui/progress.c`.

## `sources/bpf-next/tools/perf/ui/tui/setup.c`
Purpose: initialize and manage the S-Lang TUI frontend, including keyboard decoding, signal handling, resize handling, and backend registration.

Important symbols/configuration: `ui__init`, `ui__exit`, `ui__getch`, `ui__refresh_dimensions`, SIGWINCH/SIGTSTP/SIGCONT handlers, and `hist_browser__init_hpp()` call during init. Key constants from `keysyms.h` are interpreted here, including synthetic `K_TIMER`, `K_RESIZE`, `K_ERROR`.

Dependencies/integration: depends on S-Lang APIs, helpline/browser/progress setup, `perf_tui_eops`, and global `ui__lock`.

Risks: signal-heavy code and terminal-state restoration are fragile; `select`/escape-sequence handling is timing-sensitive; cleanup path uses `mutex_trylock` semantics that are easy to misread.

Study notes: this is the root of interactive TUI behavior; it explains where timer ticks and resize events come from.

## `sources/bpf-next/tools/perf/ui/tui/tui.h`
Purpose: minimal TUI-specific header.

Important symbols/configuration: declares `tui_progress__init()`.

Dependencies/integration: included by TUI setup.

Risks: none.

Study notes: intentionally tiny.

## `sources/bpf-next/tools/perf/ui/tui/util.c`
Purpose: TUI popup menus, input dialogs, info/help/question windows, and TUI-specific error ops.

Important symbols/configuration: `ui__popup_menu`, `ui_browser__input_window`, `ui__info_window`, `ui__question_window`, `ui__help_window`, `ui__dialog_yesno`, and `perf_tui_eops`. `popup_menu__run()` also exposes a mechanism for popup hotkeys via `keyp`.

Dependencies/integration: depends on generic `ui_browser` refresh/seek helpers, S-Lang drawing, `ui__getch`, helpline, and `ui__lock`.

Risks: input buffer is fixed at 50 bytes while caller-provided destination may be larger; no advanced line editing; warning/error dialogs allocate with `vasprintf`.

Study notes: many interactive paths in `browsers/hists.c` rely on these helpers.

## `sources/bpf-next/tools/perf/ui/ui.h`
Purpose: shared UI subsystem interface and global state declarations.

Important symbols/configuration: exposes `ui__lock`, `perf_gtk_handle`, `use_browser`, frontend lifecycle (`setup_browser`, `exit_browser`, `ui__init`, `ui__exit`), resize refresh, and SIGWINCH masking helpers.

Dependencies/integration: central header used across TUI/GTK/common UI code.

Risks: several globals are process-wide mutable state.

Study notes: this is the top-level UI contract.

## `sources/bpf-next/tools/perf/ui/util.c`
Purpose: generic error/warning dispatch with stdio defaults and backend registration.

Important symbols/configuration: `ui__error`, `ui__warning`, `perf_error__register`, `perf_error__unregister`, default stdio handlers, and `quiet` suppression for warnings.

Dependencies/integration: GTK and TUI install their own `perf_error_ops`.

Risks: singleton backend registration means only one UI error backend can be active at a time.

Study notes: small but important glue for consistent error reporting.

## `sources/bpf-next/tools/perf/util/addr2line.c`
Purpose: persistent `addr2line` subprocess management and parsing for source-file/line and inline-frame resolution.

Important symbols/configuration: `cmd__addr2line`, subprocess lifecycle helpers, `cmd_addr2line_configure()` to distinguish GNU binutils vs LLVM output style, `read_addr2line_record()`, `inline_list__append_record()`, and `dso__free_a2l()`. It uses a sentinel `",\n"` request to delimit multi-record output.

Dependencies/integration: depends on `struct dso` storing an `addr2line` child process, `symbol_conf.addr2line_*`, `io` buffered reads, inline-node/srcline helpers, and `subcmd/run-command`.

Risks: parser is stateful and subtle; style detection is cached globally, so mixed addr2line implementations in one process would be problematic; SIGPIPE is globally ignored after successful setup; EOF triggers subprocess cleanup/reset.

Study notes: this file is worth careful study because it handles both streaming protocol quirks and inline unwinding limits (`MAX_INLINE_NEST`).

## `sources/bpf-next/tools/perf/util/addr2line.h`
Purpose: public declaration for the addr2line lookup helper.

Important symbols/configuration: `cmd__addr2line(...)`.

Dependencies/integration: used by symbol/source-line resolution code.

Risks: header assumes callers understand ownership of returned `file` strings and inline-node side effects.

Study notes: pair with implementation for protocol details.

## `sources/bpf-next/tools/perf/util/addr_location.c`
Purpose: lifecycle helpers for `struct addr_location`, the resolved sample address context.

Important symbols/configuration: `addr_location__init`, `addr_location__exit`, `addr_location__copy`. These zero/init fields and manage `thread`/`map` refcounts.

Dependencies/integration: relies on `map__get/put/zput` and `thread__get/put/zput`.

Risks: `addr_location__copy()` assumes destination may already hold refs and releases them first.

Study notes: very small but important for ownership correctness in sample preprocessing paths.

## `sources/bpf-next/tools/perf/util/addr_location.h`
Purpose: definition of the resolved address context struct.

Important symbols/configuration: `struct addr_location` stores thread, map, symbol, srcline, address, privilege/filter/cpu/socket/parallelism, and latency fields; declares init/copy/exit helpers.

Dependencies/integration: shared data container across sample decoding and histogram building.

Risks: `srcline` is a raw pointer with no ownership semantics here.

Study notes: useful to understand what sample-to-symbol resolution produces.

## `sources/bpf-next/tools/perf/util/affinity.c`
Purpose: optional CPU-affinity management to reduce perf-event-open IPI overhead.

Important symbols/configuration: `affinity__setup`, `affinity__set`, `affinity__cleanup`, `cpu_map__set_affinity`, and helper `get_cpu_set_size()`. `struct affinity` tracks original and temporary CPU masks.

Dependencies/integration: uses `sched_getaffinity/setaffinity`, bitmap helpers, `cpu__max_cpu()`, and `perf_cpu_map`.

Risks: affinity changes are treated as best-effort and errors are ignored in some paths; mask sizing is heuristic (`min 4096 bits`); callers must cleanup to restore original affinity.

Study notes: not UI-specific despite location in `util/`; it is runtime optimization glue for event setup.

## `sources/bpf-next/tools/perf/util/affinity.h`
Purpose: affinity helper interface.

Important symbols/configuration: `struct affinity` plus setup/set/cleanup helpers and `cpu_map__set_affinity`.

Dependencies/integration: shared by code that wants temporary CPU pinning.

Risks: callers must respect setup/cleanup pairing.

Study notes: straightforward header.

## `sources/bpf-next/tools/perf/util/amd-sample-raw.c`
Purpose: AMD IBS raw-sample decoder for `perf script/report -D` style raw output.

Important symbols/configuration: global CPU/PMU capability state (`cpu_family`, `ibs_fetch_type`, `zen4_ibs_extensions`, etc.), printers `pr_ibs_*`, sample validators, `evlist__amd_sample_raw()`, `parse_cpuid()`, and `evlist__has_amd_ibs()`. It decodes multiple IBS MSR layouts and applies erratum-specific workarounds.

Dependencies/integration: depends on AMD IBS register unions from `arch/x86/include/asm/amd/ibs.h`, perf env PMU mappings/capabilities, evlist/event/sample plumbing, and raw sample payload layout.

Risks: correctness depends on CPU family/model and PMU capability flags being parsed accurately; raw data is cast directly to packed register unions; output behavior is very architecture-specific and brittle to format changes.

Study notes: this is a decoder, not collector. The family/model conditionals and errata comments are the key parts.

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-arc.c`
Purpose: ARC architecture descriptor for annotation/disassembly.

Important symbols/configuration: `arch__new_arc()` allocates `struct arch`, sets name/id, and selects `';'` as objdump comment char.

Dependencies/integration: plugs into the generic disassembly/annotation architecture registry.

Risks: minimal; only alloc/init.

Study notes: simplest architecture file in the set.

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-arm.c`
Purpose: ARM architecture-specific instruction classification for annotation.

Important symbols/configuration: `struct arch_arm` stores compiled regexes; `arm__associate_instruction_ops()` maps mnemonics to `call_ops` or `jump_ops`; `arch__new_arm()` sets comment/skip chars and compiles regexes for conditional `bl`/`b` forms.

Dependencies/integration: depends on generic annotation/disasm infra and regex library.

Risks: regex compile failure sets `errno = SYMBOL_ANNOTATE_ERRNO__ARCH_INIT_REGEXP`; instruction classification is regex-based and only covers call/jump cases.

Study notes: look at the `ARM_CONDS` regex to see exactly which mnemonics are recognized.

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-arm64.c`
Purpose: ARM64 architecture descriptor with instruction classification and a custom parser for move-like operands carrying target symbols.

Important symbols/configuration: `struct arch_arm64`, `arm64_mov__parse`, `arm64_mov_ops`, `arm64__associate_instruction_ops`, and `arch__new_arm64()`. It recognizes branches/calls/returns via regex/string checks and otherwise falls back to the move parser.

Dependencies/integration: plugs into generic `ins_ops` parsing/rendering (`mov__scnprintf`, `jump_ops`, `call_ops`, `ret_ops`).

Risks: `arm64_mov__parse()` mutates the raw operand string temporarily and relies on exact textual patterns like `...,<symbol>`; misformatted objdump output will fail parsing.

Study notes: this file is more interesting than the other arch stubs because it extracts symbolic target metadata.

## `sources/bpf-next/tools/perf/util/annotate-arch/annotate-csky.c`
Purpose: C-SKY architecture-specific instruction classification for annotation.

Important symbols/configuration: `csky__associate_ins_ops()` maps a hardcoded mnemonic set to `jump_ops`, `call_ops`, or `ret_ops`; `arch__new_csky()` fills the `struct arch`.

Dependencies/integration: used by disassembly annotation for C-SKY binaries.

Risks: mnemonic coverage is manual and incomplete by construction.

Study notes: unlike ARM/ARM64, no regex or operand parser, just string equality checks.
