## `sources/perfetto/src/trace_processor/plugins/window_operator/window_operator.cc`
- Purpose: implements `__intrinsic_window`, a SQLite virtual table that synthesizes evenly spaced `[ts, dur]` windows over a configured interval.
- Important symbols: `kSchema` defines hidden config columns plus visible `ts`, `dur`, `quantum_ts`; `BestIndex` special-cases `rowid = ?` to support “return first row only”; `Filter/Next/Eof/Column` drive cursor iteration.
- Dependencies: SQLite vtab API, `sqlite::Module<>` helpers, Perfetto SQL plugin registration, `base::StringToInt64`, `sqlite::result`.
- Integration role: registered through `WindowOperatorPlugin::RegisterSqliteModules`, exposing the intrinsic table to trace-processor SQL.
- Risks: `kWindowDur` column returns `static_cast<int>(t->window_dur)` instead of `sqlite_int64`, which can truncate large durations; `quantum == 0` falls back to whole-window step, so callers must know that semantic; `Rowid` deliberately unsupported.
- Study notes: `idxNum` is used as a boolean transport from `BestIndex` to `Filter`; `kReturnFirst` is mainly for update-like SQLite patterns needing a single row.

## `sources/perfetto/src/trace_processor/plugins/window_operator/window_operator.h`
- Purpose: declares the virtual-table module and its in-memory state.
- Important symbols: `FilterType`, `Vtab` config (`quantum`, `window_start`, `window_dur`), `Cursor` iteration state (`window_end`, `step_size`, `current_ts`, `quantum_ts`, `row_id`), `kModule = CreateModule()`.
- Dependencies: `sqlite::Module<WindowOperatorModule>` wrapper over `sqlite3_module`.
- Integration role: header-level contract used by plugin registration and SQLite module creation.
- Risks: `kType = kCreateOnly` means instances are parameterized at creation time only; default `window_dur = int64 max` is safe for SQLite typing but can amplify overflow mistakes in callers.
- Study notes: comment explicitly documents `kReturnFirst` as useful for `UPDATE`-style access patterns.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/BUILD.gn`
- Purpose: GN wiring for the Winscope importer plugin and its unit tests.
- Important configuration: guarded by `assert(enable_perfetto_winscope)`; main target is `source_set("winscope_importer")`; descriptor generation via `perfetto_cc_proto_descriptor("gen_cc_winscope_descriptor")`; tests in `perfetto_unittest_source_set("unittests")`.
- Dependencies: broad linkage across trace processor core/importers/storage/tables plus Android Winscope proto targets.
- Integration role: collects all Winscope parsing, geometry, tracking, and module sources into a plugin-consumable unit.
- Risks: source list is the authoritative manifest; missing a file here silently drops functionality from the build; feature gate means code is unavailable unless `enable_perfetto_winscope` is on.
- Study notes: test target is selective, focused on geometry/visibility/extractor/protolog/windowmanager helpers rather than every parser.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/android_input_event_parser.cc`
- Purpose: parses Android input-event protos into typed Winscope tables plus generic args.
- Important symbols: `ParseAndroidInputEvent` probes a fixed field-order array and dispatches to `ParseMotionEvent`, `ParseKeyEvent`, or `ParseWindowDispatchEvent`; each parser inserts a row, stores raw proto as base64 string-pool entry, then expands proto fields via `ProtoToArgsParser`.
- Dependencies: Android input-event pbzero decoders, `ArgsTracker`, `ArgsParser`, `ClockTracker`, Winscope proto-name mapping, stats.
- Integration role: bridges trace packets into `android_motion_events`, `android_key_events`, and `android_input_event_dispatch` storage tables.
- Risks: only the first supported subfield is parsed; parse failures only increment stats and do not abort row insertion; raw-proto base64 storage is expensive but supports later inspection/search.
- Study notes: `TryConvertMonotonicTimestampFields` adds converted boottime values as args under `kernel_time`/`down_time` when `ClockTracker` can map monotonic timestamps.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/android_input_event_parser.h`
- Purpose: declares the Android input-event parser and its timestamp-conversion helpers.
- Important symbols: `context_`, `args_parser_`, key constants `KERNEL_TIME_KEY`/`DOWN_TIME_KEY`, parse helpers for motion/key/window-dispatch events.
- Dependencies: trace-processor proto importer/types infrastructure and `ProtoToArgsParser`.
- Integration role: lightweight façade used by the Winscope importer when input-event packets are encountered.
- Risks: string keys are instance members rather than `static constexpr`, so every parser instance owns copies; otherwise straightforward.
- Study notes: monotonic conversion is intentionally encapsulated so all event variants share identical arg-writing behavior.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_message_decoder.cc`
- Purpose: decodes ProtoLog messages from message-id plus typed parameter vectors into rendered text, group tag, log level, and optional source location.
- Important symbols: `tracked_groups_`, `tracked_messages_`; `TrackGroup` handles tag collisions; `TrackMessage` stores candidate message templates plus computed parameter signature; `FormatMessage` implements supported `%` substitutions; `DecodeCollidingMessageIds` resolves or reports message-id collisions.
- Dependencies: `FlatHashMap`, `SmallVector`, stats tracker, string-format helpers.
- Integration role: stateful decoder populated by viewer config and consumed by `ProtoLogParser` for actual log packets.
- Risks: formatter supports a limited specifier set (`%d/%o/%x/%f/%e/%g/%s/%b/%%`); mismatches degrade to sentinel text and stats increments; collisions are heuristically resolved by parameter-type counts/order only.
- Study notes: collision handling is explicit product behavior, not a fatal error path; unresolved collisions are emitted as synthetic warning messages.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_message_decoder.h`
- Purpose: declares ProtoLog decoding data structures and API.
- Important symbols: `ProtoLogLevel`, `DecodedMessage`, `TrackedGroup`, `TrackedMessage`, sentinel tags `kCollisionGroupTag`/`kUnknownGroupTag`.
- Dependencies: trace-storage/context/stats and `FlatHashMap`.
- Integration role: reusable decoder object stored in Winscope context and shared across tokenization/parsing phases.
- Risks: `tracked_groups_` is keyed as `uint64_t` even though `TrackGroup` takes `uint32_t`; harmless widening, but it obscures intended domain.
- Study notes: `param_signature` caches parsed placeholder types so collision resolution avoids reparsing templates on every decode.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_parser.cc`
- Purpose: parses ProtoLog viewer config and message packets into `ProtoLogTable`.
- Important symbols: constructor interns level strings once; `ParseProtoLogMessage` deinterns string params/stacktraces via `PacketSequenceStateGeneration`, inserts a placeholder row, decodes message via `ProtoLogMessageDecoder`, then mutates the reserved row through `PopulateReservedRowWithMessage`; `ParseAndAddViewerConfigToMessageDecoder` seeds decoder state.
- Dependencies: pbzero protolog and interned-data decoders, storage/string-pool, packet-sequence interned lookup, stats.
- Integration role: runtime bridge between incremental-state viewer config and final human-readable protolog rows.
- Risks: missing interned entries are treated as “shouldn’t happen” soft errors; row is inserted before decode, so decode failure leaves a sparse/default row; `args_parser_` is constructed but unused in visible code.
- Study notes: parsing assumes viewer config is processed during tokenization before message packets are parsed.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/protolog_parser.h`
- Purpose: declares the ProtoLog parser entry points and row-population helper.
- Important symbols: `ParseProtoLogMessage`, `ParseAndAddViewerConfigToMessageDecoder`, cached `StringId`s for level labels.
- Dependencies: Winscope context, packet-sequence generation, storage, `ProtoLogMessageDecoder`.
- Integration role: public surface used by the importer module for both config and event packets.
- Risks: `args_parser_` member appears unused in the visible implementation, suggesting dead state or future planned use.
- Study notes: `PopulateReservedRowWithMessage` mutates an already inserted row reference rather than building the row in one pass.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_parser.cc`
- Purpose: parses shell transition protos, storing raw transition/search data, structured participant rows, and aggregated transition fields.
- Important symbols: `ParseTransition` writes raw proto to `WindowManagerShellTransitionProtosTable`, streams all fields into a tracker-backed args set, then sets timestamps/type/flags/handler/transaction ids and expands `changes()` into participant rows with rect tracking; `ParseHandlerMappings` populates handler-id/name mapping table.
- Dependencies: shell-transition pbzero protos, `ShellTransitionsTracker`, geometry/rect tracker, args parser, winscope proto-name mapping.
- Integration role: front-end parser that accumulates transition fragments across packets while also materializing queryable tables.
- Risks: participants are inserted per packet with no deduplication visible here; parse failures only affect stats; handler-mapping rows all store the enclosing blob’s base64, not per-mapping bytes.
- Study notes: comments clarify split responsibilities: raw proto retention for search, tracker for incremental field accumulation.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_parser.h`
- Purpose: declares shell transition parsing entry points.
- Important symbols: `ParseTransition`, `ParseHandlerMappings`, member `args_parser_`.
- Dependencies: Winscope context and `ProtoToArgsParser`.
- Integration role: small parser wrapper invoked by the broader Winscope importer.
- Risks: none beyond relying on external tracker lifecycle for eventual flush.
- Study notes: no local state besides parser/context, so most semantics live in `ShellTransitionsTracker`.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_tracker.cc`
- Purpose: owns mutable transition rows across multi-packet ingestion and computes final status/duration fields on flush.
- Important symbols: `TransitionInfo {row_id, ArgsTracker}`; setters mutate row references in `window_manager_shell_transitions`; `Flush` calls `SetStatusesAndDurations` then clears state; status derivation recognizes `merged`, `played`, and `aborted`.
- Dependencies: trace storage row references, stats tracker, `ArgsTracker`.
- Integration role: stateful accumulator paired with `ShellTransitionsParser`.
- Risks: `GetRowReference` fails if a setter is called before `AddArgsTo`/initialization and only increments a parse-error stat; status inference is order/heuristic-based and assumes merged transitions are never dispatched.
- Study notes: `ArgsTracker` flush is destructor-driven, so clearing `transitions_infos_` is an intentional commit point.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_tracker.h`
- Purpose: declares transition tracker API and retained per-transition state.
- Important symbols: mutators for every tracked timestamp/id/flag field, `AddArgsTo`, `Flush`, internal `transitions_infos_`.
- Dependencies: `ArgsTracker`, winscope tables, `TraceProcessorContext`.
- Integration role: central mutable state holder for shell transitions during parsing.
- Risks: uses `std::unordered_map<int32_t, TransitionInfo>` without visible include in this header snippet, relying on transitive inclusion elsewhere.
- Study notes: caller contract is implicit: create transition via `AddArgsTo` before any setter use.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_extractor.cc`
- Purpose: derives convenient layer orderings from a `LayersProto`: by id map and top-to-bottom draw order.
- Important symbols: `ExtractLayersById` ignores missing/duplicate ids; `ExtractLayersTopToBottom` builds root ids and `child_ids_by_z_parent`, then recursively orders children using `ExtractBottomToTop` and `SortByZThenLayerId`.
- Dependencies: `LayerDecoder`, layer helper `IsRootLayer`, STL sort/reverse/unordered_map.
- Integration role: foundational preprocessing reused by visibility and rect computations.
- Risks: duplicate ids are silently ignored after first insert; output ordering depends on recursive assumptions about `parent` vs `z_order_relative_of`.
- Study notes: algorithm implements documented SurfaceFlinger draw order where negative-z children are visited before parent and non-negative-z children after parent.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_extractor.h`
- Purpose: declares layer extraction helpers.
- Important symbols: `ExtractLayersById`, `ExtractLayersTopToBottom`, local aliases `LayersDecoder`/`LayerDecoder`.
- Dependencies: SurfaceFlinger layers pbzero types.
- Integration role: shared helper API for parser and tests.
- Risks: decoder aliases live in an unnamed namespace inside a header, giving per-translation-unit internal-linkage aliases; functional but stylistically unusual.
- Study notes: returns moved decoders by value, so callers should treat outputs as lightweight views over underlying proto bytes.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_extractor_unittest.cc`
- Purpose: validates id extraction and draw-order logic.
- Important coverage: duplicates/missing ids, pure z-order sorting, hierarchy-scoped sorting, relative layers, negative z handling, layer-id tie-breaks.
- Dependencies: `SnapshotProtoBuilder` test helper, GTest.
- Integration role: executable spec for extractor semantics used downstream by visibility/rect code.
- Risks: tests cover ordering logic but not malformed parent references or cycles.
- Study notes: expected order is top-to-bottom; helper converts results to layer-id vectors for easy assertions.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_parser.cc`
- Purpose: full parser for SurfaceFlinger layer snapshots, displays, per-layer rows, computed visibility, and computed rects.
- Important symbols: `Parse` inserts snapshot row, parses displays, derives `layers_by_id` and `layers_top_to_bottom`, runs `VisibilityComputation` and `RectComputation`, then parses each layer with computed metadata; `ParseSnapshot` uses allowed-field filtering; `InsertLayerRow` populates core columns such as parent, radii, composition type, `is_missing_z_parent`, and rect ids.
- Dependencies: args/stats infrastructure, extractor, visibility/rect computations, geometry trackers, winscope proto-name mapping.
- Integration role: central SurfaceFlinger importer path feeding several Winscope tables.
- Risks: raw proto base64 stored at snapshot and per-layer level; `allowed_fields.value()` assumes mapping exists; computed visibility/rect lookups are conditional on `has_id()`, so malformed ids degrade silently.
- Study notes: visibility reasons and blocking-layer ids are emitted as repeated args (`visibility_reason[i]`, `occluded_by[i]`, etc.), not dedicated columns.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_parser.h`
- Purpose: declares parser entry point and helper methods for snapshot/layer/display insertion.
- Important symbols: `SnapshotId`, `LayerDecoder`, `DisplayDecoder` aliases; `INVALID_LAYER_STACK = 4294967295`.
- Dependencies: SurfaceFlinger pbzero, winscope computation helpers, storage/tables.
- Integration role: public interface for SurfaceFlinger snapshot ingestion.
- Risks: `INVALID_LAYER_STACK` is a magic sentinel duplicated here rather than named from proto/platform source.
- Study notes: helper split mirrors table layout: snapshot row, per-layer row, per-display row, per-display trace rect row.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_rect_computation.cc`
- Purpose: computes trace-rect rows for SurfaceFlinger layer bounds and input regions.
- Important symbols: invalid-bounds reconstruction from display sizes, display-transform extraction, opacity inference, `TryInsertBoundsRect`, `TryInsertInputRect`, `InsertLayerTraceRectRow`, `InsertInputTraceRectRow`.
- Dependencies: geometry primitives/transforms/regions, layer/display helpers, rect/transform trackers, winscope tables, input-window proto fields.
- Integration role: converts parser-visible layer state into visualization-ready rects with depth, opacity, transform, spy, and fill-region data.
- Risks: assumes `computed_visibility_.find(layer.id())` succeeds; invalid-bounds heuristics are approximate and platform-coupled; input rects are always inserted when input info exists, even for odd/cropped frames.
- Study notes: z-depth is tracked independently for bounds and input rects per layer stack; invisible-but-valid bounds can still get rects unless recognized as sentinel invalid bounds.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_rect_computation.h`
- Purpose: declares rect computation interface and result struct.
- Important symbols: `SurfaceFlingerRects {layer_rect, input_rect}`, `RectComputation::Compute`, default invalid bounds rectangle.
- Dependencies: visibility computation types, winscope geometry/trackers/tables.
- Integration role: shared computation module called by the parser.
- Risks: header contains an unrelated `SurfaceFlingerRects` name that is later mirrored elsewhere in other domains; can confuse readers.
- Study notes: `Compute` returns a per-layer-id map, not table rows directly.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_test_utils.h`
- Purpose: builder DSL for constructing synthetic `LayersSnapshotProto` test payloads.
- Important symbols: `Layer` fluent setters for color/buffer/bounds/flags/parent/z/etc.; `SnapshotProtoBuilder::Build` serializes `protos::gen::LayersSnapshotProto`.
- Dependencies: generated proto C++ classes, winscope geometry test helpers.
- Integration role: shared fixture support for extractor/utils/visibility tests.
- Risks: default auto-assigned ids are positional; `NullifyId()` intentionally omits `id` so tests must remember builder behavior.
- Study notes: helper explicitly covers both legacy `corner_radius` and newer `corner_radii/effective_radii` fields.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_utils.h`
- Purpose: inline utilities for interpreting SurfaceFlinger layer/display proto state.
- Important symbols: transform flag enum and helpers; `layer::IsRootLayer`, `IsHiddenByPolicy`, `GetBounds`, `GetCroppedScreenBounds`, `GetTransformMatrix`, `GetCornerRadii`; `display::MakeLayerStackSpaceRect`, `GetTransformMatrix`, `GetDisplaySize`.
- Dependencies: pbzero graphics/surfaceflinger protos and winscope geometry classes.
- Integration role: low-level semantic decoding reused by extractor, visibility, rect computations, and tests.
- Risks: transform reconstruction includes platform-specific fallback for deprecated proto encoding; mistakes here propagate widely; `IsHiddenByPolicy` hardcodes magic ids/flags.
- Study notes: display transform translation emulates platform `Transform::set`; corner-radii logic merges modern and legacy fields.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_utils_unittest.cc`
- Purpose: tests core layer utility semantics.
- Important coverage: root-layer detection, hidden-by-policy rules, bounds cropping, corner-radius extraction across field variants.
- Dependencies: test builders, geometry comparison helpers, GTest.
- Integration role: guards the inline utility layer that many higher-level computations depend on.
- Risks: visible test surface is focused; no coverage here for transform reconstruction or display helpers.
- Study notes: `ConvertToLayerProto` extracts the first layer from a serialized snapshot, keeping tests compact.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_visibility_computation.cc`
- Purpose: computes per-layer visibility plus occlusion/coverage metadata and explanatory reason strings.
- Important symbols: helper predicates for hidden parent, empty buffer, effects, zero alpha, visible region, overlap/containment, opacity, display crop; `VisibilityComputation::Compute`, `IsLayerVisible`, `IsLayerVisibleInIsolation`, `GetVisibilityReasons`.
- Dependencies: layer/display helpers, geometry, string pool, pbzero color/region/transform data.
- Integration role: supplies `is_visible`, `visibility_reasons`, and blocking-layer ids for parser output and rect decisions.
- Risks: `IsHiddenByParent` and `layers_by_id_.find(...)->second` assume valid parent ids; `LayerContains` appears to read `layer.has_transform()` twice, so `transform_type_other` likely intended `other.has_transform()`; visibility rules are heuristic and tied to current platform behavior.
- Study notes: algorithm walks layers top-to-bottom, maintaining separate opaque/translucent seen sets so lower layers can be marked fully occluded, partially occluded, or merely covered.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_visibility_computation.h`
- Purpose: declares visibility result shape and computation class.
- Important symbols: `VisibilityProperties`, cached reason `StringId`s, `opaque_layer_ids`/`translucent_layer_ids`.
- Dependencies: string pool, layer utilities, geometry.
- Integration role: standalone computation object invoked from the parser.
- Risks: stateful vectors mean one computation instance is single-use/order-sensitive.
- Study notes: comments clearly distinguish “visible in isolation” from occlusion-aware final visibility.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_layers_visibility_computation_unittest.cc`
- Purpose: verifies visibility heuristics and reason emission.
- Important coverage: visible-region vs bounds fallback, hidden-by-policy/parent, zero alpha, empty buffer/no effects, null/empty visible region, occluded/covered/partially occluded behavior, layer-stack isolation.
- Dependencies: extractor helpers, test snapshot builder, `StringPool`, GTest.
- Integration role: executable specification for the nontrivial visibility rules used in parser output.
- Risks: no explicit tests for invalid transforms or display cropping in the visible subset.
- Study notes: reason assertions compare deinterned `StringPool` values in order, so test order documents reason-generation order.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_transactions_parser.cc`
- Purpose: parses SurfaceFlinger transaction trace entries into snapshot rows, per-transaction/per-layer/per-display rows, decoded flag tables, and generic args.
- Important symbols: `Parse` handles snapshot-level row plus loops over transactions, added/destroyed layers/displays; `ParseTransaction` distinguishes noop/layer/display changes; `AddLayerChangedRow` and `ParseDisplayState` lazily assign `flags_id` groups and populate `SurfaceFlingerTransactionFlagTable`; `AddArgs` optionally appends selected parent transaction fields.
- Dependencies: SurfaceFlinger transaction pbzero protos, args/stats infrastructure, string pool, winscope proto mapping.
- Integration role: turns opaque transaction traces into queryable relational data with searchable raw protos and normalized flag strings.
- Risks: repeated base64 storage is heavy; layer/display flag-id spaces are shared by counting both maps, so identity is stable only within one parser instance; there is a duplicated `eShadowRadiusChanged` entry in `all_flags_low`.
- Study notes: `AddArgs` enriches row args with transaction-level apply-token/barrier fields (`allowed_fields = {10, 11}`) when available.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/surfaceflinger_transactions_parser.h`
- Purpose: declares transaction parser helpers and caches for decoded flag groups.
- Important symbols: `layer_flag_ids_`, `display_flag_ids_`, helper methods for added/noop/layer/display cases and flag decoding.
- Dependencies: winscope tables, descriptors, `ProtoToArgsParser`.
- Integration role: public entry point for SurfaceFlinger transaction packet ingestion.
- Risks: flag-id caches are parser-instance state, so ids are not globally canonical unless parser lifetime matches trace lifetime.
- Study notes: helper split closely follows trace schema concepts: snapshot, transaction, layer change, display change, flags.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/test/protolog_message_decoder_unittest.cc`
- Purpose: unit-tests ProtoLog message decoding, collision handling, tag collision/missing cases, and parameter mismatch accounting.
- Important coverage: single-message decode, collision resolved by parameter signature, unresolved collision with multiple/no matches, group-tag collision and missing tag fallbacks, missing param substitution.
- Dependencies: manually constructed `TraceProcessorContext`, `TraceStorage`, stats/global/machine trackers, GTest/GMock.
- Integration role: validates the decoder in isolation from packet parsing.
- Risks: tests do not cover every format specifier or escaped percent handling.
- Study notes: setup shows the minimum context objects needed to use `StatsTracker` and storage-backed components in isolation.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/test/windowmanager_hierarchy_walker_unittest.cc`
- Purpose: tests `WindowManagerHierarchyWalker` extraction behavior across many proto shape variants.
- Important coverage: root-only and nested hierarchies, display/window/task/activity/token/task-fragment branches, sibling ordering, invalid child proto detection, task/window-state naming overrides, rect extraction, and proto pruning.
- Dependencies: sample proto generator, pbzero decoders for validation, string pool, GTest.
- Integration role: specification for hierarchy flattening logic used elsewhere in Winscope window-manager ingestion.
- Risks: walker implementation is not visible here, so this file is mainly a behavior contract; malformed/cyclic deeper cases are not shown.
- Study notes: helper checks ensure extracted pruned protos have children stripped, implying storage is optimized for leaf-local inspection.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/test/windowmanager_sample_protos.h`
- Purpose: synthesizes serialized WindowManager trace-entry protos for unit tests.
- Important symbols: factory methods for each hierarchy scenario, shared helpers `AddRoot` and `AddGrandchild`.
- Dependencies: protozero heap-buffer builders and multiple WindowManager/display/layout pbzero proto types.
- Integration role: reusable test-fixture source for hierarchy walker tests.
- Risks: samples are intentionally narrow and may not reflect full production proto variability.
- Study notes: methods encode naming/shape conventions directly, making the test cases easy to read without external binary fixtures.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_args_parser.cc`
- Purpose: specialized `ArgsParser` that de-interns ViewCapture string iid fields during arg emission and optionally writes resolved strings into snapshot/view rows.
- Important symbols: overrides `AddInteger`/`AddUnsignedInteger`; `TryAddDeinternedString` detects keys ending in `_iid`, writes a sibling arg without the suffix, records iid-to-string mapping in `flat_key_to_iid_args`, and increments stats on lookup failure; templated `DeinternString` wrappers support row-column setters.
- Dependencies: interned-data pbzero, packet-sequence state lookup, stats tracker, trace storage/string pool.
- Integration role: enables both ergonomic args and a persistent interned-data side table for ViewCapture traces.
- Risks: on missing interned string it writes an error marker arg but returns `false`, so caller then also writes the numeric iid via base `ArgsParser`, producing dual representations by design or accident.
- Study notes: only a fixed set of suffixes is supported (`class_name_iid`, `package_name_iid`, `view_id_iid`, `window_name_iid`, `content_description_iid`, `text_iid`).

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_args_parser.h`
- Purpose: declares the ViewCapture-specific args parser and its de-interning cache.
- Important symbols: `flat_key_to_iid_args`, `ERROR_MSG`, templated `DeinternString` helpers.
- Dependencies: base `ArgsParser`, winscope tables, trace-processor context.
- Integration role: parser-side utility consumed by `ViewCaptureParser`.
- Risks: `ERROR_MSG` is a runtime `StringView` member instead of static storage; otherwise the API is straightforward.
- Study notes: cache is keyed by interned flat-key `StringId`, not raw string, matching storage conventions.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_parser.cc`
- Purpose: parses ViewCapture snapshots and per-view rows, including de-interned args, computed visibility, and computed rect ids.
- Important symbols: `Parse` inserts snapshot row, parses allowed snapshot fields with `ViewCaptureArgsParser`, stores de-interned iid mappings, computes top-to-bottom view order plus visibility/rect maps, then iterates `views()` through `ParseView`; `AddDeinternedData` persists each `(base64_proto_id, flat_key, iid, deinterned_value)` tuple.
- Dependencies: ViewCapture pbzero, args/stats infrastructure, view extractor/visibility/rect computations, rect tracker, winscope tables.
- Integration role: core ingestion path for UI hierarchy capture traces.
- Risks: computed maps are indexed with `find(node_id)->second` and assume extractor/computation covered every parsed view id; snapshot row passed to `AddDeinternedData` uses `row.base64_proto_id.value()` from pre-insert row state, relying on row field preservation.
- Study notes: de-interned data is stored both inline in args and separately in a dedicated table for reverse lookup/search.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_parser.h`
- Purpose: declares ViewCapture parsing entry points and helpers.
- Important symbols: `Parse`, `ParseView`, `AddDeinternedData`, context/parser members.
- Dependencies: packet-sequence generation, `ViewCaptureArgsParser`, Winscope context.
- Integration role: public API used by the Winscope importer for ViewCapture packets.
- Risks: helper signatures take mutable computed maps by non-const reference even though visible code only reads them.
- Study notes: parsing is split snapshot-first then per-view, mirroring storage layout.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_rect_computation.cc`
- Purpose: computes visualization rects for ViewCapture nodes from tree structure, position, scale, translation, and scroll offsets.
- Important symbols: `DEPTH_MAGNIFICATION = 4`; internal `ViewCaptureRect` stores derived rect and transform context for descendants; `MakeRect` composes parent shifts plus node translation/scaling; `Compute` walks views top-to-bottom and inserts `WinscopeTraceRectTable` rows.
- Dependencies: winscope geometry, rect tracker, trace storage, view pbzero decoder fields.
- Integration role: geometry backend for ViewCapture visualization tables.
- Risks: parent lookup fallback treats missing parent as root; this hides malformed hierarchies; depth is purely structural, not actual rendering z-order beyond extractor ordering.
- Study notes: opacity is sourced directly from `view.alpha()`, and rect rows use `group_id = 0` for all views.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_rect_computation.h`
- Purpose: declares ViewCapture rect computation.
- Important symbols: `RectComputation::Compute`, `InsertTraceRectRow`, aliases `TraceRectTableId`, `ViewDecoder`.
- Dependencies: ViewCapture pbzero, winscope geometry/rect tracker/tables.
- Integration role: helper module invoked by `ViewCaptureParser`.
- Risks: contains an apparently stale `SurfaceFlingerRects` struct unrelated to ViewCapture and unused in the visible implementation.
- Study notes: return value is a simple `node_id -> trace_rect_id` map consumed when inserting view rows.

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_test_utils.h`
- Purpose: simple builder utilities for synthetic `ViewCapture` test payloads.
- Important symbols: `View` fluent setters for id/parent/visibility/size; `SnapshotProtoBuilder::Build` serializes a protozero `ViewCapture`.
- Dependencies: protozero heap buffer, ViewCapture pbzero proto.
- Integration role: shared support for tests of view extraction/visibility/rect logic in the winscope importer.
- Risks: helper exposes only a small subset of view fields, so more advanced geometry/alpha/scroll scenarios would need extension.
- Study notes: default ids are sequential starting at `0`, unlike some SurfaceFlinger helpers that start at `1`.
