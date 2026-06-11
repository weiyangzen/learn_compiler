## `sources/sysprof/src/sysprof/sysprof-sampled-model.c`
Purpose: `SysprofSampledModel` is a `GListModel` adapter that caps visible item count and samples positions from a larger backing model.
Important symbols/configuration: `max_items`, `real_n_items`, `model`; `get_n_items()` returns `MIN(max_items, real_n_items)`; `get_item()` maps sampled index to original index with proportional scaling; `items-changed` on the source is collapsed into a full-range `g_list_model_items_changed()` on the wrapper.
Dependencies/integration: Depends on `gio` list-model APIs and is intended for UI consumers that need a bounded model size without copying data.
Risks/study notes: Sampling is positional and lossy, not stable across source mutations; `sysprof_sampled_model_new()` unrefs the passed `model`, so callers must treat it as transfer-full despite the signature not documenting that clearly; change propagation always invalidates the whole sampled range.

## `sources/sysprof/src/sysprof/sysprof-sampled-model.h`
Purpose: Public API for the sampled list-model wrapper.
Important symbols/configuration: Exposes constructor plus `model` and `max-items` accessors; declared as a final `GObject` implementing `GListModel`.
Dependencies/integration: Consumers use it where a normal `GListModel` is accepted.
Risks/study notes: Header does not document ownership transfer semantics of `sysprof_sampled_model_new()`.

## `sources/sysprof/src/sysprof/sysprof-samples-section.c`
Purpose: UI section for sample analysis views, switching between weighted callgraph and flamegraph displays.
Important symbols/configuration: Template-bound children `callgraph_view`, `flamegraph`, `stack`; readable properties `utility-traceables` and `utility-summary` proxy to the currently relevant child view; `format_number()` is a template callback for localized integer formatting.
Dependencies/integration: Depends heavily on Adwaita/GTK templates and multiple Sysprof chart/view types; `g_type_ensure()` preloads template-referenced types.
Risks/study notes: `utility-summary` intentionally returns nothing when flamegraph is visible; behavior depends on widget ancestry checks against `AdwViewStack` visible child.

## `sources/sysprof/src/sysprof/sysprof-samples-section.h`
Purpose: Declares the final `SysprofSamplesSection` widget type derived from `SysprofSection`.
Dependencies/integration: Minimal public surface; lifecycle/behavior is driven by the `.c` file and UI template.
Risks/study notes: No public methods, so interaction is property/template based.

## `sources/sysprof/src/sysprof/sysprof-scheduler-private.h`
Purpose: Private scheduling API for incremental background work on the main loop.
Important symbols/configuration: `SysprofSchedulerCallback(deadline, user_data)` returns `gboolean` to indicate rescheduling; `add`, `add_full`, `remove`, and inline `sysprof_scheduler_clear()`.
Dependencies/integration: Internal-only header on top of `glib-object`.
Risks/study notes: Handler IDs are opaque `gsize`; `clear()` zeroes the caller slot before removal to avoid double-remove patterns.

## `sources/sysprof/src/sysprof/sysprof-scheduler.c`
Purpose: Implements a singleton low-priority `GSource` that runs queued tasks in ~1ms quanta once per frame interval.
Important symbols/configuration: `SysprofScheduler` stores a `GQueue`, cached monitor refresh `interval`, and monotonically increasing `last_handler_id`; `get_interval()` derives scheduling interval from the fastest monitor refresh rate; callbacks returning `TRUE` are requeued with `ready_time = current + interval`.
Dependencies/integration: Uses GTK/GDK monitor APIs plus GLib sources/queues; intended to smooth background work across multiple open documents.
Risks/study notes: Source lifetime is global singleton state; callback fairness is coarse FIFO-with-requeue; removal linearly scans queue; interval math assumes `gdk_monitor_get_refresh_rate()` units match the conversion formula.

## `sources/sysprof/src/sysprof/sysprof-section.c`
Purpose: Base abstract widget for major Sysprof UI sections with shared metadata and session plumbing.
Important symbols/configuration: Private fields `category`, `icon_name`, `indicator`, `title`, `session`, `utility`; writable properties mirror these fields; virtual `session_set` hook is called when session changes.
Dependencies/integration: Derived from `GtkWidget` with `GTK_TYPE_BIN_LAYOUT`; subclasses like samples/storage sections inherit shared property behavior.
Risks/study notes: `dispose()` unparents all children, so subclasses should not assume template children survive parent dispose; `set_utility()` keeps a temporary ref in `hold`, suggesting care around object replacement/destruction order.

## `sources/sysprof/src/sysprof/sysprof-section.h`
Purpose: Public declaration of the derivable `SysprofSection` base class.
Important symbols/configuration: Class vfunc `session_set`; accessors for session, title, category, icon, indicator, and utility widget.
Dependencies/integration: Pulls in `GtkWidget` and `SysprofSession`.
Risks/study notes: Core extension point for section subclasses is the `session_set` virtual.

## `sources/sysprof/src/sysprof/sysprof-series-private.h`
Purpose: Private layout of the abstract `SysprofSeries` type.
Important symbols/configuration: Instance fields `title`, `model`, `items_changed_handler`; class fields `series_item_type`, `get_series_item`, `items_changed`.
Dependencies/integration: Supports list-model adaptation layers such as time series.
Risks/study notes: Private header exposes struct internals for sibling implementation files only.

## `sources/sysprof/src/sysprof/sysprof-series.c`
Purpose: Generic abstract `GListModel` adapter that wraps a source model and optionally transforms items.
Important symbols/configuration: Implements `GListModel`; `get_item()` either returns source item directly or calls subclass `get_series_item`; `items-changed` from the source is forwarded after subclass hook runs; `title` and `model` are explicit-notify properties.
Dependencies/integration: Base class used by `SysprofTimeSeries` and likely other series wrappers.
Risks/study notes: `sysprof_series_items_changed_cb()` unconditionally calls `klass->items_changed`; subclasses must provide a valid handler or rely on the default no-op; `set_model()` emits full remove/add notifications when swapping models.

## `sources/sysprof/src/sysprof/sysprof-series.h`
Purpose: Public API for the abstract series wrapper.
Important symbols/configuration: Manual type macros rather than `G_DECLARE_*`; exposes `get/set_model` and `get/set_title`; includes autoptr cleanup.
Dependencies/integration: External code can treat subclasses as `GListModel`s with shared title/model properties.
Risks/study notes: Public header hides subclass hooks; extension requires the private header.

## `sources/sysprof/src/sysprof/sysprof-session-filters-widget.c`
Purpose: Widget for displaying and manipulating active session filters.
Important symbols/configuration: Holds `SysprofSession *session`; action `sessionfilters.remove-filter` removes a filter by index from the session’s `GtkMultiFilter`; template callbacks stringify filters, choose icon names, build action targets, and clear all filters.
Dependencies/integration: Integrates with `SysprofMarkFilter`/`SysprofMarkCatalog` and expects `sysprof_session_get_filter()` to return a `GtkMultiFilter`/`GtkEveryFilter`.
Risks/study notes: Removal is index-based, so concurrent filter mutations could invalidate positions; generic non-mark filters render as `G_OBJECT_TYPE_NAME(filter)`.

## `sources/sysprof/src/sysprof/sysprof-session-filters-widget.h`
Purpose: Declares the final GTK widget type for session filter controls.
Dependencies/integration: UI behavior is template/action driven; no public methods beyond type construction via `g_object_new`.
Risks/study notes: Session property exists only via GObject property, not explicit C API.

## `sources/sysprof/src/sysprof/sysprof-session-model-item.c`
Purpose: Lightweight wrapper pairing an underlying item with its `SysprofSession`.
Important symbols/configuration: Construct-only properties `session` and `item`; `session` is held as a weak pointer, `item` as a strong ref.
Dependencies/integration: Used by `SysprofSessionModel` to expose session-aware items to views/bindings.
Risks/study notes: Weak session reference avoids cycles but means wrapped items can outlive the session and later return `NULL` for `get_session()`.

## `sources/sysprof/src/sysprof/sysprof-session-model-item.h`
Purpose: Public declaration of the session/item wrapper object.
Important symbols/configuration: Accessors expose associated session and raw item.
Dependencies/integration: Includes top-level `sysprof.h` plus local session API.
Risks/study notes: Returned item is `gpointer`; caller needs external type knowledge.

## `sources/sysprof/src/sysprof/sysprof-session-model.c`
Purpose: `GListModel` wrapper that only exposes items when both a source model and session are set, wrapping each source item in `SysprofSessionModelItem`.
Important symbols/configuration: Fields `model`, `model_signals`, `session`; `get_n_items()` returns zero if session is absent; `items-changed` from the source is forwarded only when the current target model and session are valid.
Dependencies/integration: Bridges ordinary document models into session-aware UI/model code.
Risks/study notes: `get_item_type()` reports `G_TYPE_OBJECT` rather than the concrete wrapper type; each `get_item()` allocates a new wrapper object, so repeated access is not identity-stable.

## `sources/sysprof/src/sysprof/sysprof-session-model.h`
Purpose: Public API for constructing and configuring the session-aware wrapper model.
Important symbols/configuration: Constructor plus `model`/`session` accessors.
Dependencies/integration: Consumers can pass it anywhere a `GListModel` is expected.
Risks/study notes: Like the implementation, visible item count depends on both source model and session presence.

## `sources/sysprof/src/sysprof/sysprof-session-private.h`
Purpose: Private helper declaration for session-specific item description.
Important symbols/configuration: `_sysprof_session_describe(SysprofSession*, gpointer item)`.
Dependencies/integration: Used by hover/inspection UI like the time scrubber.
Risks/study notes: Internal API only; description coverage depends on concrete item types handled in `sysprof-session.c`.

## `sources/sysprof/src/sysprof/sysprof-session.c`
Purpose: Central state object for a profiling session, holding document, time selection/visibility, filters, axes, and analysis toggles.
Important symbols/configuration: Fields include `GtkEveryFilter *filter`, `visible_time_axis`, `selected_time_axis`, three `SysprofTimeSpan`s, and multiple boolean analysis flags; `sysprof_session_set_document()` initializes all time spans from the document span; `select_time()` clamps and may expand visible range; `zoom_to_selection()` syncs visible to selected; `filter_by_mark()` clears all existing filters then appends a single `SysprofMarkFilter`.
Dependencies/integration: Connects document data, filtering, time navigation, value axes, and descriptive formatting for several `SysprofDocument*` item types.
Risks/study notes: Many flags are simple stored booleans with no side effects in this file; filter API assumes multi-filter semantics; `ignore-process-0` defaults differ on `__aarch64__`; `_sysprof_session_describe()` only handles marks, counter values, logs, and processes.

## `sources/sysprof/src/sysprof/sysprof-session.h`
Purpose: Public API for session state management.
Important symbols/configuration: Exposes document/filter/time-span getters, time axes, selection/zoom operations, and mark filtering.
Dependencies/integration: Core state object referenced by sections, scrubbers, wrappers, and utilities.
Risks/study notes: Public header does not expose setters for most boolean tuning flags even though they exist as GObject properties.

## `sources/sysprof/src/sysprof/sysprof-sidebar.c`
Purpose: Sidebar widget that mirrors a `GtkStack` of `SysprofSection` pages into a selectable list.
Important symbols/configuration: `stack_signals` tracks bind/unbind of a target `GtkStack`; `sysprof_sidebar_create_row()` builds rows from section title/icon/indicator; row activation switches stack visible child; header function inserts separators when section category changes.
Dependencies/integration: Assumes stack pages contain `SysprofSection` children; uses `gtk_list_box_bind_model()` over `gtk_stack_get_pages()`.
Risks/study notes: Selection initializes to row 0 on bind regardless of stack’s preexisting visible page; row keeps an extra `"SECTION"` data ref for later lookup.

## `sources/sysprof/src/sysprof/sysprof-sidebar.h`
Purpose: Declares the final sidebar widget type.
Dependencies/integration: Designed to be configured through the `stack` GObject property.
Risks/study notes: No explicit C-level accessor API shown.

## `sources/sysprof/src/sysprof/sysprof-single-model.c`
Purpose: Minimal `GListModel` containing zero or one object.
Important symbols/configuration: Single field `item`; `get_n_items()` returns 1 when set; `get_item_type()` reflects runtime object type when populated; `set_item()` emits remove/add `items-changed` notifications around replacement.
Dependencies/integration: Useful for binding APIs that expect list models even for singleton state.
Risks/study notes: Replacing an item emits two separate change notifications rather than one combined change.

## `sources/sysprof/src/sysprof/sysprof-single-model.h`
Purpose: Public API for the single-item model.
Important symbols/configuration: Constructor and item get/set functions.
Dependencies/integration: Generic over any `GObject`.
Risks/study notes: Ownership is by strong ref inside the model.

## `sources/sysprof/src/sysprof/sysprof-split-layer.c`
Purpose: Chart-layer container that vertically splits available space between top and bottom child layers.
Important symbols/configuration: Holds `top` and `bottom` `GtkWidget*`; custom `measure()` takes max child size and doubles vertical requirement; `size_allocate()` gives each half the height with `floor/ceil` split.
Dependencies/integration: Subclass of `SysprofChartLayer`; composes two other chart layers.
Risks/study notes: No custom draw/snapshot, so visual output depends entirely on children; uneven heights are possible by floor/ceil rounding.

## `sources/sysprof/src/sysprof/sysprof-split-layer.h`
Purpose: Public declaration of the split chart layer.
Important symbols/configuration: Getter/setter signatures are exposed, but parameter names in declarations appear swapped (`set_bottom(..., top)`, `set_top(..., bottom)`), though types are correct.
Dependencies/integration: Used as another `SysprofChartLayer`.
Risks/study notes: The swapped parameter names are harmless to ABI but confusing for readers and documentation tooling.

## `sources/sysprof/src/sysprof/sysprof-stack-size.c`
Purpose: Tiny value object representing a stack size and its label.
Important symbols/configuration: Read/write properties `size` and `label`; getters only, no explicit setter API beyond `g_object_new`/properties.
Dependencies/integration: Likely used in UI models for configuration or reporting.
Risks/study notes: `size` upper bound is hardcoded to `4096*32`; no validation beyond property range.

## `sources/sysprof/src/sysprof/sysprof-stack-size.h`
Purpose: Public declaration of the stack-size object.
Important symbols/configuration: Exposes read accessors for `size` and `label`.
Dependencies/integration: Simple `GObject` carrier.
Risks/study notes: Construction is property-based only.

## `sources/sysprof/src/sysprof/sysprof-storage-section.c`
Purpose: Section that builds disk read/write counter pairs for storage visualization.
Important symbols/configuration: Keeps `GListStore *pairs` of `SysprofPair`; `session_set` scans document counters for category `"Disk"` and names starting with `"Total Reads ("`, then looks up corresponding `"Total Writes (...)"`.
Dependencies/integration: Uses `SysprofSection` session hook, document counter enumeration, and UI template types like `SysprofChart`/`SysprofDuplexLayer`.
Risks/study notes: Pairing relies on string conventions in counter names; stale pairs are only cleared when session becomes `NULL`, not explicitly before repopulating on non-NULL session changes.

## `sources/sysprof/src/sysprof/sysprof-storage-section.h`
Purpose: Declares the storage section widget type.
Dependencies/integration: Behavior is session-driven via inherited `SysprofSection`.
Risks/study notes: No public methods; consumers likely use template/properties only.

## `sources/sysprof/src/sysprof/sysprof-symbol-label-private.h`
Purpose: Declares a symbol-display widget and its public API, despite the `-private` filename.
Important symbols/configuration: Constructor plus symbol get/set functions for `SysprofSymbol`.
Dependencies/integration: Requires GTK and `sysprof.h`.
Risks/study notes: Naming suggests internal use even though it exposes a full type and API surface.

## `sources/sysprof/src/sysprof/sysprof-symbol-label.c`
Purpose: GTK widget that renders a symbol name and annotates it with CSS classes based on symbol kind.
Important symbols/configuration: Child `GtkInscription *text`; property `symbol`; `kind_classes[]` maps `SysprofSymbolKind` enum ordinals to CSS class names; `set_symbol()` updates CSS class, label text, and suppresses updates when `_sysprof_symbol_equal()` says symbols are equivalent.
Dependencies/integration: Depends on internal symbol equality helper and public symbol APIs.
Risks/study notes: `kind_classes` assumes enum values align with array indices; stale CSS would result if enum ordering changes.

## `sources/sysprof/src/sysprof/sysprof-task-row.c`
Purpose: Template-backed row widget for displaying and canceling a `SysprofDocumentTask`.
Important symbols/configuration: Property `task`; widget action `task.cancel` calls `sysprof_document_task_cancel()` when a task exists.
Dependencies/integration: UI template determines visual binding; integrates with task model objects from `sysprof.h`.
Risks/study notes: No signal hookups to task completion/progress are visible here; it is a thin action host.

## `sources/sysprof/src/sysprof/sysprof-task-row.h`
Purpose: Declares the final task row widget type.
Dependencies/integration: Intended for template/property use.
Risks/study notes: No public helper methods besides type access.

## `sources/sysprof/src/sysprof/sysprof-time-filter-model.c`
Purpose: `GListModel` wrapper that exposes only the slice of a time-sorted source model inside a requested `SysprofTimeSpan`.
Important symbols/configuration: Holds a `GtkExpression` for item time extraction, a `GtkSliceListModel` for the active slice, `inclusive` mode to extend one item left/right, and binary-search helpers `binary_search_gte/lte`; defaults to expression `SYSPROF_TYPE_DOCUMENT_FRAME.time` and an unbounded span.
Dependencies/integration: Assumes source model is ordered by the expression’s `int64` time value; used to cheaply window time-series and event models without copying.
Risks/study notes: Correctness depends on source sort order; binary-search edge handling is subtle and worth testing; `set_expression()` notifies but does not call `update()`, so changing expression after model setup leaves slice bounds stale until another triggering change occurs.

## `sources/sysprof/src/sysprof/sysprof-time-filter-model.h`
Purpose: Public API for constructing and configuring the time-windowing model.
Important symbols/configuration: Exposes model, expression, and time-span accessors.
Dependencies/integration: Consumers can supply alternate expressions for non-default timestamp fields.
Risks/study notes: Header does not expose the `inclusive` property even though implementation supports it through GObject properties.

## `sources/sysprof/src/sysprof/sysprof-time-label.c`
Purpose: GTK widget that formats either a duration or an absolute time offset into a compact label.
Important symbols/configuration: Modes `MODE_TIME_OFFSET` and `MODE_DURATION`; property trio `duration`, `time-offset`, `show-zero`; `set_internal()` chooses unit formatting from microseconds to seconds and updates both duration/time-offset notifies.
Dependencies/integration: Uses `SYSPROF_NSEC_PER_SEC` and plain GTK label composition.
Risks/study notes: One widget stores only one active mode, so the inactive getter returns `0`; formatting strings use narrow non-breaking spaces in some branches and plain spaces in others.

## `sources/sysprof/src/sysprof/sysprof-time-label.h`
Purpose: Public declaration of the time label widget and its formatting controls.
Important symbols/configuration: Constructor plus getters/setters for zero visibility, duration, and time offset.
Dependencies/integration: Reusable presentation widget for timelines and inspectors.
Risks/study notes: API exposes both duration and offset even though the underlying widget is mode-based.

## `sources/sysprof/src/sysprof/sysprof-time-ruler.c`
Purpose: Custom-drawn timeline ruler showing tick labels over the session’s visible time span.
Important symbols/configuration: Property `session`; snapshot computes tick interval heuristically from visible duration, aligns ticks relative to document start, and draws labels plus vertical lines; `get_label_at_point()` maps an x-coordinate to formatted document-relative time.
Dependencies/integration: Reads selected/visible/document time spans from `SysprofSession`; redraws on `notify::selected-time` and `notify::visible-time`.
Risks/study notes: Tick-spacing heuristics are hand-tuned and include many thresholds; there is a typo-like duplicate `G_GNUC_BEGIN_IGNORE_DEPRECATIONS` with no matching begin/end symmetry in the visible snippet.

## `sources/sysprof/src/sysprof/sysprof-time-ruler.h`
Purpose: Public API for the timeline ruler widget.
Important symbols/configuration: Constructor, session accessor, and hover-label helper.
Dependencies/integration: Used by the scrubber to show current pointer time.
Risks/study notes: `get_label_at_point()` is UI-coordinate dependent and returns newly allocated strings.

## `sources/sysprof/src/sysprof/sysprof-time-scrubber.c`
Purpose: Interactive timeline container that hosts charts, shows hover readouts, supports drag selection, and triggers zoom to selection.
Important symbols/configuration: Template children include `ruler`, `timecode`, `informative`, `zoom`, `vbox`; pointer motion drives `set_motion()`, which updates timecode and uses `sysprof_chart_layer_lookup_item()` plus `_sysprof_session_describe()` for contextual text; drag gestures select a time span mapped from x-range; custom `GtkBuildable` handler accepts `<child type="chart">`.
Dependencies/integration: Sits above session state, time ruler, chart layers, and descriptive session helpers; visibility of zoom button tracks whether selected and visible ranges differ.
Risks/study notes: `gtk_widget_compute_point()` logic in `set_motion()` appears inverted (`if (!compute_point) { ... lookup_item ... }`), so informative hover text may be gated incorrectly; selection math assumes charts begin at x=0.

## `sources/sysprof/src/sysprof/sysprof-time-scrubber.h`
Purpose: Public API for the interactive time scrubber.
Important symbols/configuration: Constructor, session accessors, and `add_chart()`.
Dependencies/integration: Used as a container widget for multiple timeline charts.
Risks/study notes: Additional children are expected through buildable type `"chart"` or manual `add_chart()` calls.

## `sources/sysprof/src/sysprof/sysprof-time-series-item-private.h`
Purpose: Private constructor declaration for `SysprofTimeSeriesItem`.
Important symbols/configuration: `_sysprof_time_series_item_new(item, x_expression, y_expression)`.
Dependencies/integration: Used by `SysprofTimeSeries` to wrap source items with begin/end expressions.
Risks/study notes: Ownership expectations are implicit; caller passes already-ref’d expressions.

## `sources/sysprof/src/sysprof/sysprof-time-series-item.c`
Purpose: Immutable wrapper exposing begin time, end time, duration, and raw item for a time-series entry.
Important symbols/configuration: Stores `begin_time_expression`, `end_time_expression`, and `item`; getters evaluate expressions on demand into `GValue` and compute duration as `end - begin`.
Dependencies/integration: Output item type for `SysprofTimeSeries`.
Risks/study notes: `_new()` assigns `item` and expressions directly without taking additional refs, so callers must pass owned references consistently; repeated getter calls re-evaluate expressions each time.

## `sources/sysprof/src/sysprof/sysprof-time-series-item.h`
Purpose: Public read-only API for the wrapped time-series item.
Important symbols/configuration: Accessors for `begin_time`, `end_time`, `duration`, and raw `item`.
Dependencies/integration: Consumers receive these from `SysprofTimeSeries` via `GListModel`.
Risks/study notes: Underlying item type remains opaque `gpointer`.

## `sources/sysprof/src/sysprof/sysprof-time-series.c`
Purpose: Concrete `SysprofSeries` subclass that turns source items into `SysprofTimeSeriesItem` objects using GTK expressions.
Important symbols/configuration: Properties `begin-time-expression`, `end-time-expression`, `label-expression`; series item type is `SYSPROF_TYPE_TIME_SERIES_ITEM`; constructor takes ownership of model/expressions and clears caller refs after `g_object_new`.
Dependencies/integration: Feeds chart layers such as `SysprofTimeSpanLayer`; label expression is used later for in-chart labeling.
Risks/study notes: Changing expressions only updates stored refs/notifications; there is no visible cache invalidation or synthetic `items-changed`, so downstream normalized/derived views must react through property bindings rather than model change events.

## `sources/sysprof/src/sysprof/sysprof-time-series.h`
Purpose: Public API for creating and configuring time-series wrappers.
Important symbols/configuration: Constructor plus expression accessors and `sysprof_time_series_dup_label(position)`.
Dependencies/integration: Central adapter for timeline/chart code built on arbitrary source models.
Risks/study notes: The API assumes positions in the wrapper correspond directly to positions in the underlying source model.

## `sources/sysprof/src/sysprof/sysprof-time-span-layer.c`
Purpose: Chart layer that renders time spans as horizontal bars and instantaneous events as diamond markers, with optional per-label auto-coloring.
Important symbols/configuration: Holds `axis`, `series`, two `SysprofNormalizedSeries` (`normal_x`, `normal_x2`), a `GBindingGroup` that binds series expressions into those normalized series, `colors_hash` for label-to-color assignment, and configurable `color`/`event_color`; `lookup_item()` reverse-maps pointer coordinates to source items.
Dependencies/integration: Depends on normalized-series infrastructure, `SysprofTimeSeries` labels, chart-layer accent colors, and Adwaita dark-mode detection.
Risks/study notes: `set_event_color()` mistakenly updates `self->color_set` instead of `self->event_color_set`, so custom event-color state tracking looks wrong; auto-color hash grows per distinct label; rendering assumes normalized x arrays are aligned by index.

## `sources/sysprof/src/sysprof/sysprof-time-span-layer.h`
Purpose: Public API for the time-span chart layer.
Important symbols/configuration: Exposes creation plus axis/series/color setters and getters.
Dependencies/integration: Intended for use inside Sysprof chart compositions.
Risks/study notes: Read-only normalized-series properties exist only at the GObject level, not via explicit header API.

## `sources/sysprof/src/sysprof/sysprof-traceables-utility.c`
Purpose: Utility widget for showing traceables and, for a selected traceable, symbolized content from the session document.
Important symbols/configuration: Properties `session` and `traceables`; template callbacks `format_time_offset()` and `symbolize_traceable()`; time formatting converts document-frame offsets into `HH:MM:SS.ssss`-style strings.
Dependencies/integration: Requires `SysprofSession` and `SysprofDocumentTraceable`/symbol lookup APIs from the document.
Risks/study notes: `symbolize_traceable()` returns `NULL` if session or document is absent, so template consumers must tolerate empty nested models; formatting helper assumes the cell object has an `"item"` property returning a `SysprofDocumentFrame`.

## `sources/sysprof/src/sysprof/sysprof-traceables-utility.h`
Purpose: Declares the final traceables utility widget type.
Dependencies/integration: Configured through GObject properties and template usage.
Risks/study notes: No explicit C convenience API beyond type registration.
