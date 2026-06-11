## `sources/sysprof/src/sysprof/sysprof-callgraph-view.c`
Abstract `GtkWidget` implementing the main callgraph browser UI: functions list, callers list, descendants tree, and utility side-channel models (`utility-summary`, `utility-traceables`). Core symbols are the large GObject property surface controlling `SysprofCallgraphFlags`, async reload pipeline (`sysprof_callgraph_view_queue_reload()` -> `sysprof_document_callgraph_async()` -> `reload_cb`), and selection handlers that lazily fetch descendants, summaries, and traceables. Dependencies are GTK4 list/tree/sort models, `libpanel`, Sysprof document/callgraph/frame/symbol APIs, and template resources. Integration role is “controller widget” between profiling data and bound UI templates; subclass hooks `load`, `unload`, `augment_func`, `augment_size` allow specialized views. Risks: reload churn/cancellation races, silent async errors mostly logged/ignored, and `set_traceables()` only updates signal target/notify here, so external reload behavior depends on signal binding firing.

## `sources/sysprof/src/sysprof/sysprof-callgraph-view.h`
Public API for the abstract callgraph view type and its runtime-tunable filters. Exposes getters/setters for document, traceables, and flag-like view options that directly drive reloads in the `.c` file. Dependencies are GTK and Sysprof public headers. Study note: this header is the ABI contract for higher-level sections/widgets embedding a callgraph view; it intentionally hides template children and subclass vfuncs.

## `sources/sysprof/src/sysprof/sysprof-category-icon.c`
Tiny final `GtkWidget` that renders a solid rectangle filled from a static category-to-color table keyed by `SysprofCallgraphCategory`. Important pieces are `category_colors[]`, `snapshot()`, property `category`, and helper `sysprof_callgraph_category_get_color()`. It depends on the callgraph category enum from Sysprof and GTK snapshot rendering. Risk: setter rejects category `<= 0`, so “uncategorized” cannot be set through API even though it is the default property value and initial state.

## `sources/sysprof/src/sysprof/sysprof-category-icon.h`
Public declaration for the category icon widget plus the reusable `sysprof_callgraph_category_get_color()` helper. Integration role is mostly template/property binding support. Study note: this is small but important because other widgets can reuse the same color mapping without instantiating the widget.

## `sources/sysprof/src/sysprof/sysprof-chart-layer-factory-private.h`
Private hook declaring `_sysprof_chart_layer_factory_setup()`, which applies a template to a `SysprofChartLayerItem`. It couples the public factory type to internal chart item plumbing. Study note: this is intentionally private because callers are expected to use `SysprofChart`, not manually extend item templates.

## `sources/sysprof/src/sysprof/sysprof-chart-layer-factory.c`
Construct-only helper object that loads a GTK template from a resource or raw `GBytes` and applies it to chart-layer items via `gtk_builder_extend_with_template()`. Key configuration is `scope`, `resource`, `bytes`, plus `constructed()` logic that lazily resolves resources into bytes. Dependencies are GTK builder internals and `SysprofChartLayerItem`. Integration role: lets `SysprofChart` instantiate per-model-item chart layers declaratively from UI templates. Risks: failures are warnings/critical logs rather than recoverable errors, and template extension relies on fairly specialized GTK builder behavior.

## `sources/sysprof/src/sysprof/sysprof-chart-layer-factory.h`
Public constructor surface for creating factories from a resource path or `GBytes`. It provides no setup API publicly; actual application is internal. Study note: useful for declarative chart assembly without exposing builder details to consumers.

## `sources/sysprof/src/sysprof/sysprof-chart-layer-item-widget.c`
Adapter widget that wraps a `SysprofChartLayerItem` and re-parents that item’s current `layer` child into itself. Important logic is `notify::layer` handling, forwarding of `lookup_item` and `snapshot_motion` to the current child layer, and defensive `disposed` flagging. Dependencies are `SysprofChartLayer`, `SysprofChartLayerItem`, and GTK parenting APIs. Risk: this relies on reparenting layer widgets live; any external parent ownership assumptions would break.

## `sources/sysprof/src/sysprof/sysprof-chart-layer-item-widget.h`
Declaration for the adapter widget plus `new(item)` constructor. Integration role is internal chart infrastructure, not a domain widget. Study note: the type subclasses `SysprofChartLayer`, so it can stand in for a real layer inside chart hit-testing and hover rendering.

## `sources/sysprof/src/sysprof/sysprof-chart-layer-item.c`
Simple object pairing an arbitrary source `item` with a mutable `SysprofChartLayer`. Important symbols are construct-only `item`, notify-on-change `layer`, and the minimal ownership model in `dispose()`. Dependencies are just GObject and `SysprofChartLayer`. Integration role: the factory/template system binds per-row data to a chart layer instance. Risk: `get_item()` returns `gpointer`, so type safety is entirely conventional.

## `sources/sysprof/src/sysprof/sysprof-chart-layer-item.h`
Public declaration of the item/layer pairing object. It exposes raw `gpointer` access to the payload and typed access to the chart layer. Study note: despite being public, it looks primarily intended for internal template/binding usage.

## `sources/sysprof/src/sysprof/sysprof-chart-layer-private.h`
Private accessors for globally cached accent foreground/background colors used by chart layers. Integration role is theme-derived color sharing. Study note: values are populated by `sysprof-chart-layer.c` CSS change handling, so callers depend on at least one layer having resolved CSS.

## `sources/sysprof/src/sysprof/sysprof-chart-layer.c`
Abstract base class for interactive chart overlays. Key responsibilities are `title` property storage, derived `chart` property via ancestor lookup, tooltip generation by resolving hovered items through `SysprofSession`, and CSS-derived accent color caching. Dependencies include `SysprofChart`, `SysprofWindow`, `SysprofSession`, and GTK widget lifecycle hooks. Integration role: common base for concrete layers such as columns/lines and wrapper layers. Risks: tooltip generation knowingly violates layering by reaching up to the window/session, and accent colors are process-global statics updated by whichever layer sees CSS changes.

## `sources/sysprof/src/sysprof/sysprof-chart-layer.h`
Public derivable API for chart layers. The class vfuncs `lookup_item` and `snapshot_motion` define hit-testing and hover overlay behavior used by `SysprofChart`. Study note: all higher-level chart interactivity hinges on subclasses implementing these two hooks coherently.

## `sources/sysprof/src/sysprof/sysprof-chart.c`
Composite `GtkWidget` managing a stack of `SysprofChartLayer` children plus optional data-driven layer instantiation from a `GListModel`. Core behavior includes pointer tracking, hover overlay routing to the picked child layer, click activation via `activate-layer-item` signal, and list-model synchronization that materializes each model row as a `SysprofChartLayerItemWidget`. Dependencies are GTK controllers, `SysprofChartLayerFactory`, `SysprofChartLayerItem`, `SysprofSession`, and CSS init. Integration role: reusable chart container for sections that display time/value data. Risks: `items_changed_cb()` performs position-sensitive child insertion/removal manually, so off-by-one or model/child divergence would be costly; factory-created layer setup errors are only logged downstream.

## `sources/sysprof/src/sysprof/sysprof-chart.h`
Public API for the chart container, its session/title/model properties, layer management, and `activate_layer_item` virtual signal. Dependencies are GTK, `SysprofSession`, and chart-layer types. Study note: `sysprof_chart_new()` is declared here but not implemented in the shown chunk, so consumers likely construct through templates or another compilation unit.

## `sources/sysprof/src/sysprof/sysprof-color-iter-private.h`
Private iterator struct and API for cycling through a fixed palette of `GdkRGBA` colors. Integration role is lightweight shared color assignment for charts/graphs. Study note: header exposes stack-allocated iterator state, avoiding allocations in callers.

## `sources/sysprof/src/sysprof/sysprof-color-iter.c`
Implements one-time initialization of a 14-color palette and cyclic iteration over it. Important configuration is the hard-coded hex palette and `g_once_init_enter/leave` guarded static storage. Dependencies are GLib and GDK RGBA parsing. Risk: palette is process-global and immutable; callers get repetition after 14 series/items.

## `sources/sysprof/src/sysprof/sysprof-column-layer.c`
Concrete `SysprofXYLayer` subclass rendering 1-pixel-wide vertical bars from normalized XY data, with hover highlighting and item lookup. Key routines are `snapshot()`, `get_index_at_coord()`, and delegation to the bound `SysprofXYSeries` model for hit-tested items. Dependencies include XY-layer/series APIs, chart-layer accent colors, GTK snapshot math, and Graphene rectangles. Risks: hover-color “set” flag is recorded but not used in rendering decisions, hit-testing scans linearly, and column width is fixed at 1 pixel so dense data can alias heavily.

## `sources/sysprof/src/sysprof/sysprof-column-layer.h`
Public API for the column chart layer and its color/hover-color properties. Integration role is as a reusable chart primitive in UI templates or programmatic chart composition. Study note: factory function returns `SysprofChartLayer*`, not the concrete type, reinforcing polymorphic use.

## `sources/sysprof/src/sysprof/sysprof-counters-section.c`
Minimal `SysprofSection` subclass whose main work is loading the `sysprof-counters-section.ui` template and ensuring referenced types exist. Dependencies show the template likely embeds charts, time series, span layers, and document counter types. Integration role is a declarative section shell rather than logic-heavy code. Risk: almost all behavior is hidden in the UI resource/bindings, so code-only review has limited visibility.

## `sources/sysprof/src/sysprof/sysprof-counters-section.h`
Declaration-only header for the counters section type. Study note: no public methods suggests the section is template-driven and mostly managed through standard widget APIs.

## `sources/sysprof/src/sysprof/sysprof-cpu-section.c`
CPU-focused `SysprofSection` with template-bound scrubber and two column views. Main logic is disposal cleanup for models and default sorting of the event list by `time_column`. Dependencies include charts, time scrubber/filtering, line/span layers, CPU info, and counter document types. Integration role: orchestrates a richer CPU detail page while deferring rendering/data binding to templates. Risk: logic is thin here, so actual semantics depend on template expressions and model wiring not shown.

## `sources/sysprof/src/sysprof/sysprof-cpu-section.h`
Declaration for the CPU section widget. No extra API beyond type registration. Study note: all interesting extensibility is internal/template-based.

## `sources/sysprof/src/sysprof/sysprof-credits.h`
Header-only static author/artist string tables. It depends only on GLib macros and exposes data through translation-unit-local `static const gchar *` arrays. Integration role is metadata for about dialogs or similar UI. Risk: because arrays are `static` in a header, each including C file gets its own copy.

## `sources/sysprof/src/sysprof/sysprof-css-private.h`
Private declaration for `_sysprof_css_init()`, the module-level CSS bootstrap. Integration role is one-time theme/style installation shared by chart code. Study note: intentionally private because callers should not manage style-provider lifecycle directly.

## `sources/sysprof/src/sysprof/sysprof-css.c`
Implements one-time loading of `/org/gnome/sysprof/style.css` into a global `GtkCssProvider`, registering resources first. Dependencies are GResource-backed Sysprof assets and GTK display style providers. Integration role: ensures custom CSS names used by chart/layer widgets resolve at runtime. Risk: not thread-safe beyond simple static check and assumes `gdk_display_get_default()` is valid when first called.

## `sources/sysprof/src/sysprof/sysprof-dbus-section.c`
DBus-focused section widget with a chart, scrubber, column view, and template callbacks for formatting DBus metadata. Important helpers are `flags_to_string()`, `format_message_type()`, `format_serial()`, `format_bus_type()`, and `format_size()`. Dependencies include GDBus enums/flags, chart widgets, document DBus message types, and a DBus utility widget. Risks: `g_type_class_ref()` results are never unreffed, and `flags_to_string()` will emit raw hex residue for unknown bits, which is useful but indicates incomplete symbolic coverage.

## `sources/sysprof/src/sysprof/sysprof-dbus-section.h`
Declaration for the DBus section type. No methods beyond type registration. Study note: most behavior is encoded in the UI template plus the formatting callbacks from the `.c` file.

## `sources/sysprof/src/sysprof/sysprof-dbus-utility.c`
Small utility/details widget holding a `SysprofDocumentDBusMessage` property and a GTK template. Core behavior is straightforward object ownership and template initialization. Dependencies are GTK and Sysprof document DBus message types. Integration role: detail panel or popover component used from DBus-related sections/views.

## `sources/sysprof/src/sysprof/sysprof-dbus-utility.h`
Public declaration for the DBus utility widget and its message getter/setter. Study note: this is a thin binding-friendly property wrapper around a UI template.

## `sources/sysprof/src/sysprof/sysprof-duplex-layer.c`
Composite chart layer that vertically stacks an `upper_layer` and `lower_layer` inside a `GtkBoxLayout`. Important API is the two layer properties and reparenting logic in the setters. Dependencies are only `SysprofChartLayer` and GTK layout APIs. Integration role: combine two interactive layers into a single chart-layer object. Risk: no forwarding of `lookup_item` or hover behavior is implemented here, so interactivity depends entirely on child widgets being directly picked by `SysprofChart`.

## `sources/sysprof/src/sysprof/sysprof-duplex-layer.h`
Declaration for the duplex layer and accessors for upper/lower child layers. Study note: `sysprof_duplex_layer_new()` is declared but not shown in this subset, implying implementation elsewhere or an omitted part.

## `sources/sysprof/src/sysprof/sysprof-energy-section.c`
Another largely template-driven `SysprofSection`, structurally similar to CPU/DBus sections: scrubber, column view, default time sort, and type ensures for chart/time-series widgets. Dependencies suggest it visualizes document counters and marks over time. Integration role is energy profiling presentation. Risk: all real data semantics are externalized into the UI resource.

## `sources/sysprof/src/sysprof/sysprof-energy-section.h`
Declaration for the energy section type. Study note: the `G_DECLARE_FINAL_TYPE` macro uses `ENERG_SECTION` as the type prefix token, which is unusual but valid if consistent.

## `sources/sysprof/src/sysprof/sysprof-entry-popover.c`
Reusable `GtkPopover` with title/message labels, text entry, action button, and custom signals for `activate`, `changed`, and `insert-text`. Important behavior includes button/entry property proxies, forwarding Enter to button activation when `ready`, and intercepting editable delegate `insert-text` to allow validation/filtering. Dependencies are GTK widgets/templates only. Integration role: generic small input workflow component. Risks: signal names overlap GTK conventions, and interception depends on the editable delegate implementation remaining compatible.

## `sources/sysprof/src/sysprof/sysprof-entry-popover.h`
Public derivable API for the entry popover, documenting the three custom signals and exposing simple property helpers plus `select_all()`. Integration role is reusable UX plumbing across dialogs/popovers needing validated text entry. Study note: signal docs make this one of the clearer ABI-facing headers in the set.

## `sources/sysprof/src/sysprof/sysprof-expression-map-model.c`
Custom `GListModel`/`GtkSectionModel` adapter that maps each source-model item through a `GtkExpression`, caches the resulting object, and watches the expression for per-item changes. Important structures are `ItemData`, `WatchData`, `mapped_items` as a `GSequence`, and the model/expression setter paths that rebuild caches and forward `items-changed`/`sections-changed`. Dependencies are GTK expressions/watches, GListModel, and GSequence. Integration role: lets UI/model code project list items into derived objects while remaining live-updating. Risks: expression evaluation failures abort via `g_error()`, watch notifications rescan the full model linearly to rediscover the changed item, and watch callbacks hold raw item/self pointers whose lifetime assumptions depend on model/watch behavior.

## `sources/sysprof/src/sysprof/sysprof-expression-map-model.h`
Public constructor and property API for the expression-mapping model. It exposes the adapter as an object type while the list/section interfaces are implicit. Study note: callers need to know it is also a `GListModel`; that contract is not stated in function names but is established by the implementation.

## `sources/sysprof/src/sysprof/sysprof-files-section.c`
Files section showing captured files in a `GtkColumnView`, with activation opening textual file contents in a transient Adwaita window. Key logic is `activate_cb()`, which validates UTF-8 before populating a read-only monospace `GtkTextView`, and `format_size()` for display. Dependencies are Adwaita windowing widgets, Sysprof document file objects, and time-label utilities. Risks: binary/non-UTF8 files are silently ignored, and only the prefix up to invalid UTF-8 is displayed if corruption appears after the first byte.

## `sources/sysprof/src/sysprof/sysprof-files-section.h`
Declaration for the files section type. Study note: behavior is user-action heavy but entirely internal; no public helpers are exposed for custom opening logic.

## `sources/sysprof/src/sysprof/sysprof-flame-graph.c`
Large custom widget rendering an interactive flame graph from a `SysprofCallgraph`. Core pieces are the packed `FlameRectangle` array, background generation worker (`generate_worker`) that linearizes tree nodes into rectangles, cached render node reuse, pointer hit-testing with `bsearch`, tooltip composition, click-to-re-root behavior, and async retrieval of node-specific utility traceables. Dependencies include callgraph internals (`sysprof-callgraph-private.h`, `SysprofCallgraphNode` fields), color/category helpers, custom animation support, Graphene/GSK/Pango, and a private timsort implementation. Integration role: high-performance visualization component for callgraph exploration. Risks: it depends on private callgraph structure layout, uses `G_MAXUINT16` compressed coordinates which can quantize wide graphs, background generation has no cancellation/versioning so older tasks could theoretically race newer state, and tooltip/sample math assumes nonzero root counts.

## `sources/sysprof/src/sysprof/sysprof-flame-graph.h`
Public API for constructing the flame graph widget and setting/getting its callgraph. Integration role is straightforward embedding in templates or view controllers. Study note: utility-traceables is intentionally read-only and not surfaced here beyond the property installed in `.c`.

## `sources/sysprof/src/sysprof/sysprof-frame-source.c`
Standalone GLib `GSource` implementation approximating a frame clock at a target FPS for non-widget code. Important logic is custom `prepare/check/dispatch`, frame counting based on monotonic time, reset behavior when time jumps or stalls, and convenience constructors `sysprof_frame_source_add[_full]`. Dependencies are only GLib main-loop APIs. Integration role: reusable timing primitive for animations or periodic updates outside GTK frame clocks. Risks: `sysprof_frame_source_add_full()` accepts a `priority` parameter but never applies it to the source, so caller intent is ignored.

## `sources/sysprof/src/sysprof/sysprof-frame-source.h`
Public declaration of the frame-source helper functions. Study note: the API is C-GLib style and lightweight, with no exposed source subtype.

## `sources/sysprof/src/sysprof/sysprof-frame-utility.c`
Template-backed utility widget displaying details for a `SysprofDocumentFrame` within a `SysprofSession`. Important symbols are the `session` and `frame` properties and `format_time_offset()`, which formats nanosecond offsets into `HH:MM:SS.xxxx`. Dependencies are GTK templates, Sysprof session/document frame types, and Sysprof time constants. Risk: the time formatting math appears inconsistent, mixing seconds-scaled values with repeated division by `SYSPROF_NSEC_PER_SEC`, so subsecond formatting deserves scrutiny.

## `sources/sysprof/src/sysprof/sysprof-frame-utility.h`
Declaration for the frame utility widget. No public accessors beyond the type itself are exposed, so templates/property bindings likely drive usage. Study note: this is another “UI shell around properties” type.

## `sources/sysprof/src/sysprof/sysprof-graphics-section.c`
Very thin graphics section widget that loads a template, binds a column view/time column, and sets default ascending sort by time. Dependencies visible here are only `SysprofSection` and GTK column view APIs. Integration role is a presentation section whose data and interactions are template-defined. Risk: with no dispose override or type ensures, runtime failures would mainly come from template/resource mismatches.

## `sources/sysprof/src/sysprof/sysprof-graphics-section.h`
Declaration-only header for the graphics section type. Study note: like several other section headers, it signals that most behavior is intentionally hidden behind GTK templates rather than C API.
