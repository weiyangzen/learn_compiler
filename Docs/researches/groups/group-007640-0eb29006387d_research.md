## `sources/sysprof/src/sysprof/sysprof-greeter.c`
Purpose: main recording-launch window (`AdwWindow`) for configuring a `SysprofRecordingTemplate`, starting captures to memory/file, and opening existing captures. Important symbols: `SysprofGreeter` template children mirror UI controls; `sysprof_greeter_create_profiler()` copies UI state into the template, persists it via `_get_default_state_file()`, then calls `sysprof_recording_template_apply()`. Dependencies: GTK/Adwaita templates, `SysprofProfiler`, `SysprofRecordingTemplate`, `SysprofRecordingPad`, `sysprof_power_profiles_new()`, stack-size/power-profile helpers, file dialogs. Integration role: entrypoint between configuration UI and actual recording/session loading; it also seeds persisted defaults back into the UI on init. Risks/study notes: many TODO/error paths silently return; `choose_file_for_record_cb()` appears to recurse by reusing itself as the alert callback, which is worth verifying in the `.ui`/dialog flow; environment validation is strict ASCII-ish `KEY=VALUE` checking; user-stack controls are hidden on non-x86.

## `sources/sysprof/src/sysprof/sysprof-greeter.h`
Public declaration for the greeter window. Exposes only `SYSPROF_TYPE_GREETER` and `sysprof_greeter_new()`, keeping all behavior/template wiring private in the `.c`. Integration role: lightweight constructor header for app code. Study note: no public properties/actions are declared here; consumers treat it as an opaque widget.

## `sources/sysprof/src/sysprof/sysprof-line-layer.c`
Purpose: chart layer rendering XY data as a line/spline, optionally dashed/filled, with hover hit-testing. Important symbols: `sysprof_line_layer_snapshot()` draws with Cairo over normalized XY arrays from `_sysprof_xy_layer_get_xy()`; `snapshot_motion()` and `lookup_item()` find nearest points within `NEAR_DISTANCE`; properties are `antialias`, `color`, `dashed`, `fill`, `spline`. Dependencies: `SysprofXYLayer`, `SysprofChartLayer`, Cairo/GDK color helpers, chart accent color fallback. Integration role: reusable visualization primitive for many charts. Risks/study notes: X data is assumed sorted and silently skips regressions; color semantics use a synthetic black fallback to distinguish “unset” vs explicit color; hover search is linear over visible range.

## `sources/sysprof/src/sysprof/sysprof-line-layer.h`
Public API for `SysprofLineLayer`, exposing constructor and style toggles. It subclasses `SysprofXYLayer`, so flip-Y comes from the parent despite declarations here for `get/set_flip_y`. Study note: header advertises flip-Y methods but this file does not implement them, implying inheritance-based availability rather than local implementation.

## `sources/sysprof/src/sysprof/sysprof-logs-section.c`
Purpose: logs/results section widget showing log records in a `GtkColumnView` and synchronizing chart-layer activation back to the table. Important symbols: `sysprof_logs_section_activate_layer_item_cb()` finds the clicked `SysprofDocumentLog`, selects it, and triggers `"list.scroll-to-item"` on a view child; format helpers convert counts, filtered ints, and `GLogLevelFlags` to display strings. Dependencies: `SysprofSection`, chart APIs, log document types, bitset index, time-label/series/span-layer widgets. Integration role: bridges timeline interactions and tabular log inspection. Risks/study notes: selection lookup is O(n); assumes the column-view model is a `GtkSingleSelection`.

## `sources/sysprof/src/sysprof/sysprof-logs-section.h`
Opaque section type declaration for logs UI. No public methods beyond the GType. Integration role: section registration/template instantiation only.

## `sources/sysprof/src/sysprof/sysprof-mark-chart-item-private.h`
Private model object declaration for per-catalog chart rows in the marks section. Exposes constructor plus getters for wrapped `SysprofMarksSectionModelItem`, owning `SysprofSession`, derived `SysprofMarkCatalog`, and produced `SysprofTimeSeries`. Study note: private header indicates this is internal glue, not stable public API.

## `sources/sysprof/src/sysprof/sysprof-mark-chart-item.c`
Purpose: adapt one marks-section catalog item into a time-filtered, sampled `SysprofTimeSeries` suitable for chart display. Important symbols: `constructed()` extracts the underlying `SysprofMarkCatalog`, feeds it into `SysprofTimeFilterModel`, and binds session `"selected-time"` to filter `"time-span"`; `init()` builds pipeline `catalog -> filtered -> sampled -> time_series` using mark `time`, `end-time`, and `message` expressions. Dependencies: session selection state, `SysprofSampledModel`, `SysprofTimeFilterModel`, `SysprofTimeSeries`, marks model item wrapper. Integration role: per-row backing model for `SysprofMarkChartRow`. Risks/study notes: `PROP_MAX_ITEMS` mutates sampled-model limits immediately; getters mostly return raw retained pointers without extra validation.

## `sources/sysprof/src/sysprof/sysprof-mark-chart-row-private.h`
Private widget declaration for one chart row in the marks chart list. Exposes `item` getter/setter only. Integration role: internal row renderer that consumes `SysprofMarkChartItem`.

## `sources/sysprof/src/sysprof/sysprof-mark-chart-row.c`
Purpose: row widget containing a `SysprofChart`/`SysprofTimeSpanLayer` plus context-menu actions for mark visibility/filtering. Important symbols: actions `markchartrow.toggle-catalog` and `markchartrow.filter-by-mark`; `sysprof_mark_chart_row_activate_layer_item_cb()` selects/zooms session time to a clicked mark span; `button_pressed_cb()` lazily builds a `GtkPopoverMenu` from a template `GMenuModel`. Dependencies: `SysprofMarkChartItem`, `SysprofSession`, `SysprofMarksSectionModelItem`, chart/time-span layer, GTK gestures/popovers. Integration role: interactive per-catalog visualization row in the marks section. Risks/study notes: context menu is parented lazily and survives until dispose; activation ignores zero-duration marks.

## `sources/sysprof/src/sysprof/sysprof-mark-chart.c`
Purpose: container widget mapping a `SysprofMarksSectionModel` into a `GtkListView` of `SysprofMarkChartRow`s. Important symbols: `map_func()` turns each model item into a `SysprofMarkChartItem` and binds parent `"max-items"` to child `"max-items"`; `toggle_group_button_clicked_cb()` dispatches `"markssection.toggle-group"` using catalog group names and flips icon/hidden state. Dependencies: marks section model, map-list model, internal CSS/resources, mark chart row/item types. Integration role: top-level chart side of the marks section, coordinating grouped visibility. Risks/study notes: group-button hidden state is tracked via ad hoc object data; correctness depends on group name stability.

## `sources/sysprof/src/sysprof/sysprof-mark-chart.h`
Public constructor and marks-model setter/getter for the marks chart widget. Keeps `max-items` property implicit rather than via explicit API. Integration role: embed chart in other section UIs via property binding/template use.

## `sources/sysprof/src/sysprof/sysprof-mark-filter.c`
Purpose: `GtkFilter` that matches frames whose time offsets fall inside any non-zero-duration mark interval from a catalog. Important symbols: custom RB-tree interval index (`SysprofMarkFilterNode`) augmented with subtree `max`; `populate_intervals()` converts mark absolute times to document-relative spans; `sysprof_mark_filter_match()` performs interval-tree lookup in roughly O(log n). Dependencies: `SysprofDocument`, `SysprofMarkCatalog`, document frames/marks, BSD-style `tree.h`. Integration role: efficient reusable filter for time-overlap queries against marks. Risks/study notes: comparator likely has a bug (`end_nsec >` case returns `-1` instead of `1`), which can corrupt RB ordering; on duplicate interval insertion, population aborts early after freeing the new node, so later marks are skipped.

## `sources/sysprof/src/sysprof/sysprof-mark-filter.h`
Public API for constructing a mark-overlap `GtkFilter` from a document and catalog. Only exposes `new()` and `get_catalog()`. Study note: header includes `sysprof-session.h` for document/catalog types rather than narrower forward declarations.

## `sources/sysprof/src/sysprof/sysprof-mark-table.c`
Purpose: table view for marks, with row activation selecting the corresponding session time span. Important symbols: `sysprof_mark_table_activate_cb()` loads the activated `SysprofDocumentMark`, constructs `[begin, begin+duration]`, and calls `sysprof_session_select_time()` if non-zero duration; `session` is the only public property. Dependencies: session, time-filter model, time label, column-view template resources/CSS. Integration role: tabular companion to mark charts. Risks/study notes: activation selects but does not zoom; zero-duration marks are ignored.

## `sources/sysprof/src/sysprof/sysprof-mark-table.h`
Public declaration for the mark table widget with constructor and `session` accessors. Integration role: embedding point for marks section templates. Study note: simple wrapper around internal template-driven UI.

## `sources/sysprof/src/sysprof/sysprof-marks-section-model-item.c`
Purpose: thin wrapper around either a single `GObject` or a `GListModel`, with an extra `visible` flag, while itself implementing `GListModel`. Important symbols: `get_n_items()`/`get_item()` forward either to wrapped model or singleton item; setting `item` connects wrapped `"items-changed"` directly to `g_list_model_items_changed()` on self. Dependencies: GObject/GIO list-model interfaces only. Integration role: common wrapper for both mark catalogs and groups so visibility can participate in GTK filter expressions. Risks/study notes: `item` is construct-only and untyped (`G_TYPE_OBJECT`); propagation assumes wrapped model item type fits all consumers.

## `sources/sysprof/src/sysprof/sysprof-marks-section-model-item.h`
Public-ish declaration for the wrapper item plus visibility toggles. Important role: exposes just enough for other internal widgets/models to unwrap catalogs and flip visibility. Study note: although installed like a normal header, naming and usage suggest internal subsystem API.

## `sources/sysprof/src/sysprof/sysprof-marks-section-model.c`
Purpose: session-backed aggregate model for marks UI, exposing raw and filtered group/catalog/mark list models while itself implementing `GListModel` over visible sorted marks. Important symbols: `sysprof_marks_section_model_connect()` builds a GTK model pipeline using expression-map, flatten, filter-list, and sort-list models; visibility filtering is based on `SysprofMarksSectionModelItem.visible`; session changes tear down and rebuild all derived models. Dependencies: `SysprofSession`, `SysprofDocument`, `SysprofExpressionMapModel`, GTK list-model/filter/sorter infrastructure. Integration role: central data source for marks chart, summary, and table views. Risks/study notes: heavy composition makes ownership/signal lifetimes important; there is no explicit unhook for the `"items-changed"` signal on `filtered_marks`, relying on object disposal.

## `sources/sysprof/src/sysprof/sysprof-marks-section-model.h`
Public API for the marks section aggregate model. Exposes session setter/getter and accessors for raw/filtered group, catalog, and mark models. Study note: model itself is also a `GListModel`, but that interface is implicit in the header.

## `sources/sysprof/src/sysprof/sysprof-marks-section.c`
Purpose: top-level marks section tying summary table, mark chart, and mark table together. Important symbols: action `"markssection.toggle-group"` iterates all catalog wrappers and flips `visible` for matching `sysprof_mark_catalog_get_group()`; `format_mark_label()` joins mark name/message for UI; init sorts summary by median descending. Dependencies: mark chart/table widgets, section model, sampled/session/time-series helpers, chart layer types. Integration role: orchestrator for mark-focused analysis UI. Risks/study notes: group toggling is O(n catalogs) and group-name based; no deduping/normalization of group names is visible here.

## `sources/sysprof/src/sysprof/sysprof-marks-section.h`
Opaque section declaration for marks UI. No public methods. Integration role: used by templates/section registry only.

## `sources/sysprof/src/sysprof/sysprof-memory-callgraph-view.c`
Purpose: memory-specialized subclass of `SysprofCallgraphView` that augments callgraph nodes with allocation sizes and configures sorters/progress columns. Important symbols: `AugmentMemory { size, total }`; `augment_memory()` adds allocation size to current node and ancestors; fraction helpers compute self/total percentages against root totals; `load()` installs sorter callbacks for callers/descendants/functions and defaults all views to descending total. Dependencies: generic callgraph view/node/frame/symbol APIs, `SysprofDocumentAllocation`, custom progress cell widget. Integration role: renders memory callgraph analysis from allocation traces. Risks/study notes: negative allocation sizes are clamped to zero; sort comparators divide by `root->total` without guarding zero, unlike the display helpers.

## `sources/sysprof/src/sysprof/sysprof-memory-callgraph-view.h`
Public type/constructor for the memory callgraph view. Uses manual GType macros rather than `G_DECLARE_FINAL_TYPE`, likely for ABI/style consistency with older code. Integration role: embed specialized callgraph widget in memory section.

## `sources/sysprof/src/sysprof/sysprof-memory-section.c`
Purpose: memory analysis section, including leak detection and a memory callgraph view. Important symbols: `session_set()` spawns a background `GTask`; worker fetches allocation bitset, runs `sysprof_leak_detector_detect()`, then builds a bitset-index model over the document; readable `leaks` property exposes the result model. Dependencies: section/session/document internals, leak detector, bitset index, memory callgraph view, chart/value-axis/XY helpers. Integration role: async analysis section that augments recorded memory data with detected leaks. Risks/study notes: no cancellation path is wired; if session changes rapidly, stale async results could race unless higher-level lifetimes prevent it.

## `sources/sysprof/src/sysprof/sysprof-memory-section.h`
Opaque declaration for the memory section widget. Public API is only the type. Study note: `leaks` property is readable in the implementation but not surfaced as a C accessor.

## `sources/sysprof/src/sysprof/sysprof-metadata-section.c`
Purpose: simple metadata section backed by a template and a `GtkColumnView`. Important symbols: only template binding and disposal are present. Dependencies: `SysprofSection`, document metadata type, time label widget. Integration role: static viewer for metadata records. Risks/study notes: all behavior is declarative in the `.ui`; code offers no extra logic.

## `sources/sysprof/src/sysprof/sysprof-metadata-section.h`
Opaque declaration for metadata section. No public API beyond type registration. Integration role: template-instantiated section widget.

## `sources/sysprof/src/sysprof/sysprof-network-section.c`
Purpose: network section that pairs RX/TX counters and exposes them as a list model for charts/tables. Important symbols: `sysprof_network_section_session_set()` scans document counters for category `"Network"` and names prefixed `"RX "`, rewrites first char to build matching `"TX "` name, then stores `SysprofPair{rx,tx}` in `pairs`; readable `pairs` property backs the template. Dependencies: section/session/document counters, `SysprofPair`, duplex/chart layers. Integration role: data-preparation layer for network visualizations. Risks/study notes: pairing relies on exact naming convention and a brittle `alt_name[0] = 'T'` transform.

## `sources/sysprof/src/sysprof/sysprof-network-section.h`
Opaque declaration for the network section. No extra API. Integration role: section type used by UI resources.

## `sources/sysprof/src/sysprof/sysprof-normalized-series-item.c`
Purpose: wrapper object holding an original series item plus a normalized `[0,1]` double value. Important symbols: construct-only `item` and `value` properties; getters expose underlying item and computed value. Dependencies: plain GObject only. Integration role: output item type for `SysprofNormalizedSeries`. Risks/study notes: no type specialization for `item`; consumers must know expected underlying object type.

## `sources/sysprof/src/sysprof/sysprof-normalized-series-item.h`
Public declaration for normalized series items. Exposes only getters, not construction. Integration role: consumed by UI/chart code reading normalized outputs from `SysprofNormalizedSeries`.

## `sources/sysprof/src/sysprof/sysprof-normalized-series.c`
Purpose: derived `SysprofSeries` that lazily normalizes values from another series against a `SysprofAxis` using a `GtkExpression`. Important symbols: `values` array stores normalized doubles; `missing` `EggBitset` tracks positions needing recomputation; scheduler callback incrementally evaluates items and emits `items-changed` batches; axis `"range-changed"` invalidates all cached values; `inverted` flips normalized values as `1 - x`. Dependencies: `SysprofSeries`, `SysprofAxis`, GTK expressions, internal scheduler, `EggBitset`. Integration role: reusable transformation layer between raw numeric data and chart-ready normalized series items. Risks/study notes: `new()` ignores its `expression` argument and does not set the property, so normalization cannot work unless caller sets expression later; implementation defines `get_value_at()` but header declares `sysprof_normalized_series_value_at()`, indicating an API mismatch.

## `sources/sysprof/src/sysprof/sysprof-normalized-series.h`
Public API for normalized series. Exposes constructor, property accessors, and value-array access. Risks/study notes: declared `sysprof_normalized_series_value_at()` name does not match implementation (`get_value_at`), so this header/implementation pair appears inconsistent.

## `sources/sysprof/src/sysprof/sysprof-pair.c`
Purpose: trivial generic two-object container. Important symbols: construct-only `first` and `second` object properties, released in `finalize()`. Dependencies: GObject only. Integration role: used by network section to keep RX/TX counter pairs together. Study note: no typed getters are provided, so most access is likely via property bindings in UI/templates.

## `sources/sysprof/src/sysprof/sysprof-pair.h`
Opaque declaration for `SysprofPair`. No public accessors beyond standard GObject property access. Integration role: utility holder object for bindings.

## `sources/sysprof/src/sysprof/sysprof-power-profiles.c`
Purpose: build a `GtkStringList` of available power profiles, querying UPower over D-Bus with a fallback static list. Important symbols: synchronous `g_dbus_connection_call_sync()` on `org.freedesktop.UPower.PowerProfiles` property `"Profiles"`; always prepends empty string for “No Change”; fallback order is `""`, `power-saver`, `performance`, `balanced`. Dependencies: GIO D-Bus, GTK string list. Integration role: powers the greeter’s power-profile combo row. Risks/study notes: synchronous system-bus call on UI path may stall startup; order from D-Bus is accepted as returned.

## `sources/sysprof/src/sysprof/sysprof-power-profiles.h`
Single-function header returning a `GListModel` of profile names. Integration role: narrow utility API for recording configuration UI.

## `sources/sysprof/src/sysprof/sysprof-process-dialog.c`
Purpose: process-details dialog window for a `SysprofDocumentProcess`. Important symbols: `process` property with getters/setters; `format_address()` formats `SysprofAddress` as hex for template bindings. Dependencies: Adwaita window, `SysprofDocumentProcess`, `SYSPROF_TYPE_THREAD_INFO`. Integration role: detail pop-up opened from process charts/tables. Study note: almost all presentation logic lives in the `.ui`.

## `sources/sysprof/src/sysprof/sysprof-process-dialog.h`
Public declaration for the process dialog with `process` property accessors. Integration role: constructor-by-properties object used from process section callbacks.

## `sources/sysprof/src/sysprof/sysprof-processes-section.c`
Purpose: processes section showing process lifetime/timeline data and a process table, both opening `SysprofProcessDialog` on activation. Important symbols: `show_dialog()` derives dialog title from `sysprof_document_process_dup_title()`; `activate_layer_item_cb()` handles chart activation; `process_table_activate_cb()` handles column-view activation; table sorts by `time_column` ascending on init. Dependencies: process dialog, chart/layer widgets, session/single/time-series models, time labels. Integration role: process-centric inspection entrypoint. Risks/study notes: assumes chart native/window exists for transient parenting; dialog creation is synchronous and per-activation.

## `sources/sysprof/src/sysprof/sysprof-processes-section.h`
Opaque declaration for the processes section. No public methods. Integration role: section registration/template use.

## `sources/sysprof/src/sysprof/sysprof-progress-cell-private.h`
Private header for a custom progress-bar-like cell widget. Exposes constructor plus `fraction` getter/setter. Integration role: reused by callgraph views for self/total percentage columns.

## `sources/sysprof/src/sysprof/sysprof-progress-cell.c`
Purpose: custom accessible percentage cell that overlays text above a trough/progress fill rather than using standard GTK progress bars. Important symbols: manual `measure`, `size_allocate`, and `snapshot` implementations; dual labels (`label` and clipped `alt_label`) create contrasting text over the filled portion; `fraction` updates visible progress width, text, and accessibility values. Dependencies: Adwaita bins, internal CSS init, GTK accessibility APIs. Integration role: richer progress display for tables/callgraphs. Risks/study notes: width allocation uses `MAX(1, width*fraction)` when visible, so tiny non-zero fractions still render one pixel; widget is fully custom, so CSS/theme assumptions matter.

## `sources/sysprof/src/sysprof/sysprof-recording-pad.c`
Purpose: modal-ish recording progress window shown while a capture is running, with stop support and automatic opening of the finished recording. Important symbols: `constructed()` holds the application and starts `sysprof_recording_wait_async()`; close request triggers `sysprof_recording_stop_async()` once; wait callback shows an error dialog on failure or reopens the capture from duplicated FD via `sysprof_window_open_fd()`. Dependencies: `SysprofRecording`, `SysprofApplication`, `SysprofRecordingTemplate`, window-opening helpers, Adwaita dialogs. Integration role: runtime bridge between active profiler session and post-capture analysis window. Risks/study notes: failed stop/wait path uses deprecated message dialog APIs; `closed` flag prevents duplicate stop requests.

## `sources/sysprof/src/sysprof/sysprof-recording-pad.h`
Public constructor for the recording progress window. Takes `SysprofRecording` and optional template. Integration role: launched from greeter after async recording starts.

## `sources/sysprof/src/sysprof/sysprof-recording-template.c`
Purpose: persistent configuration object for recordings plus factory for profilers and document loaders. Important symbols/config: many boolean/string/strv properties capture recording toggles, command/cwd/env, power profile, debug dirs, and stack size; `apply()` translates template state into a configured `SysprofProfiler`, including optional spawnable command, env merging, LD_PRELOAD for memory allocation tracing, power/system/network/dbus/log instruments, and external subprocess captures (`eglinfo`, `glxinfo`, `lsusb`, `lspci`); `new_from_file()`/`save()` serialize with JSON-GLib; `setup_loader()` builds a `SysprofMultiSymbolizer` with bundled/kallsyms/ELF/jitmap and optional debuginfod support. Dependencies: large slice of sysprof capture/runtime API, JSON-GLib, util state-file helper, debuginfod conditional compilation. Integration role: core config and persistence layer shared by greeter, recorder, and document loader setup. Risks/study notes: `finalize()` frees `environ` with `g_free` instead of `g_strfreev`, which looks wrong; `apply()` returns `FALSE` on parse failure despite declared pointer return type, relying on NULL-equivalence; `env` is built but never passed into `spawnable` in visible code, so environment customization may be incomplete unless hidden side effects exist elsewhere.

## `sources/sysprof/src/sysprof/sysprof-recording-template.h`
Public API for recording templates: create/load/save, apply to profiler, and create document loaders for file or FD. Also defines `SYSPROF_RECORDING_TEMPLATE_ERROR` and the command-line parse error enum. Integration role: shared stable surface between UI and capture/loader subsystems.
