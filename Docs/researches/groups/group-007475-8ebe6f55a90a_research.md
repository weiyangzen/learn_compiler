## `sources/perfetto/protos/perfetto/protovm/vm_program.proto`
Purpose: schema for a small ProtoVM patch/merge program. Key symbols: `VmProgram`, `VmInstruction` with `oneof operation`, `AbortLevel`, `VmOpSelect` path traversal, register load, merge/set/delete ops, and `VmCursorEnum` for SRC/DST/BOTH cursors. Dependencies: self-contained. Integration role: defines binary-compatible instruction encoding for patch-style updates used by trace patch formats. Risks/study: proto2 optional fields mean many defaults are implicit; `VmOpSelect.PathComponent` semantics (`is_repeated`, map lookup via register, nested instructions) are the densest part to study because execution behavior depends on cursor and nesting rules.

## `sources/perfetto/protos/perfetto/trace/BUILD.gn`
Purpose: top-level build graph for trace protos. Important config: splits sources into `proto_sources_non_minimal` and `proto_sources_minimal`, exposes grouped targets `zero`, `lite`, `cpp`, generates descriptors via `perfetto_proto_library("@TYPE@")`, and has a heavy optional `merged_trace_@TYPE@` syntax-check target. Dependencies: many subdirs (`android`, `chrome`, `etw`, `ftrace`, etc.), plus `../config` and `../protovm`. Integration role: central assembly point controlling which proto generators run and which descriptor roots are exported. Risks/study: adding a proto to the wrong list changes binary size and transitive linkage; `@TYPE@` expansion and separate minimal/non-minimal targets are important build conventions.

## `sources/perfetto/protos/perfetto/trace/android/BUILD.gn`
Purpose: Android-specific trace proto build organization, including Winscope. Important config: base Android target, `winscope_common`, `winscope_regular`, `winscope_extensions` (zero-only generation, custom `import_dirs`), `perfetto_winscope_extensions_zero`, and descriptor-generating `winscope_@TYPE@`. Dependencies: `../../common`, many Android proto files, and descriptor consumer in trace processor. Integration role: separates direct `TracePacket` Android protos from Winscope extension protos and descriptor generation. Risks/study: `winscope_extensions_@TYPE@` only generates `zero`, so readers needing `lite/cpp` should not assume all generator variants exist.

## `sources/perfetto/protos/perfetto/trace/android/android_aflags.proto`
Purpose: snapshot of Android aconfig flag state. Key symbols: `AndroidAflags`, nested `Flag`, enums for permission, value source, storage backend, and type. Dependencies: self-contained. Integration role: transports device configuration flag inventory into traces for debugging/analysis. Risks/study: `value` and `staged_value` are stringly typed for future extensibility, so consumers must not assume boolean-only semantics; comment says it must stay in sync with an external source proto.

## `sources/perfetto/protos/perfetto/trace/android/android_game_intervention_list.proto`
Purpose: records parsed game mode interventions. Key symbols: `AndroidGameInterventionList`, `GamePackageInfo`, `GameModeInfo`, and parse/read error flags. Dependencies: self-contained. Integration role: trace-side snapshot of package-specific game tuning state. Risks/study: `parse_error` and `read_error` make partial snapshots possible; `resolution_downscale`/`fps` are floats and may need tolerant comparison.

## `sources/perfetto/protos/perfetto/trace/android/android_input_event.proto`
Purpose: detailed Android input tracing schema for motion, key, and dispatch-to-window events. Key symbols: `AndroidMotionEvent`, nested `Pointer`/`AxisValue`, `AndroidKeyEvent`, `AndroidWindowInputDispatchEvent`, wrapper `AndroidInputEvent` `oneof`; many fields use custom `typedef` annotations and `jstype = JS_STRING` for large ints. Dependencies: imports `typedef.proto`. Integration role: canonical structured input event payload for Winscope and trace packet ingestion, including redacted variants. Risks/study: timestamp meaning varies by wrapper event; redacted vs non-redacted branches are separate fields, and typed integer annotations are metadata only, not enum enforcement.

## `sources/perfetto/protos/perfetto/trace/android/android_log.proto`
Purpose: Android logcat packet format with event logs and stats. Key symbols: `AndroidLogPacket.LogEvent`, `Arg` `oneof`, `Stats`; imports log constants enums. Dependencies: `protos/perfetto/common/android_log_constants.proto`. Integration role: carries log buffers into Perfetto while preserving event-log structured args and flush-time counters. Risks/study: `timestamp` uses CLOCK_REALTIME unlike much of Perfetto, so clock alignment matters; `args` only apply to `LID_EVENTS`.

## `sources/perfetto/protos/perfetto/trace/android/android_system_property.proto`
Purpose: snapshot of system properties. Key symbols: `AndroidSystemProperty` with repeated `PropertyValue {name,value}`. Dependencies: self-contained. Integration role: simple name/value dump for Android runtime configuration. Risks/study: no privacy annotations here; consumers should treat property contents carefully outside this schema.

## `sources/perfetto/protos/perfetto/trace/android/app/statusbarmanager.proto`
Purpose: enum holder mirroring status bar window states. Key symbols: `StatusBarManagerProto.WindowState` and `TransientWindowState`. Dependencies: self-contained. Integration role: imported by higher-level window-manager traces for stable symbolic values. Risks/study: no fields/messages beyond enums, so it is purely a type namespace.

## `sources/perfetto/protos/perfetto/trace/android/app/window_configuration.proto`
Purpose: proto representation of Android `WindowConfiguration`. Key symbols: `WindowConfigurationProto` with bounds and typed `windowing_mode`/`activity_type`. Dependencies: imports `graphics/rect.proto` and `typedef.proto`. Integration role: reused in configuration, remote animation, and WM dumps to normalize window config state. Risks/study: integer fields are still plain `int32`; the `typedef` option only documents intended enum domains.

## `sources/perfetto/protos/perfetto/trace/android/app_wakelock_data.proto`
Purpose: compact wakelock event encoding with interning. Key symbols: `AppWakelockInfo` and `AppWakelockBundle` with parallel `intern_id` and `encoded_ts` arrays. Dependencies: self-contained. Integration role: reduces trace size for frequent wakelock acquire/release activity. Risks/study: bundle decoding depends on paired-array positional alignment and bit-packed timestamp/event encoding; single-packet shortcut fields (`info`, `acquired`) are special cases.

## `sources/perfetto/protos/perfetto/trace/android/bluetooth_trace.proto`
Purpose: aggregated Bluetooth HCI traffic stats. Key symbols: `BluetoothTracePacketType` and `BluetoothTraceEvent` with counts, lengths, interval duration, and optional command/event breakdown fields. Dependencies: self-contained. Integration role: compact periodic telemetry rather than raw packet dumps. Risks/study: `duration` is `uint32` despite nanosecond comment; payload is summary-level and packet-type-specific fields are only meaningful for some enum values.

## `sources/perfetto/protos/perfetto/trace/android/camera_event.proto`
Purpose: high-detail camera pipeline profiling for frames and session topology. Key symbols: `AndroidCameraFrameEvent`, `CaptureResultStatus`, `CameraNodeProcessingDetails`, `AndroidCameraSessionStats.CameraGraph` with nodes/edges and vendor extension blobs. Dependencies: self-contained. Integration role: records per-frame timings plus slower-changing graph/session metadata. Risks/study: many timestamps are CLOCK_BOOTTIME and semantically distinct; vendor blobs are opaque versioned payloads, so stable consumers should gate on `vendor_data_version`.

## `sources/perfetto/protos/perfetto/trace/android/content/activityinfo.proto`
Purpose: enum mirror for Android screen orientation constants. Key symbols: `ActivityInfoProto.ScreenOrientation`. Dependencies: self-contained. Integration role: shared type source for WM/configuration protos. Risks/study: enum contains negative values, so readers/generators must preserve signed semantics.

## `sources/perfetto/protos/perfetto/trace/android/content/configuration.proto`
Purpose: Android resource/device/global configuration dump. Key symbols: `ConfigurationProto`, `ResourcesConfigurationProto`, `DeviceConfigurationProto`, `GlobalConfigurationProto`; field `mnc` is privacy-annotated, `locales` is deprecated, and `window_configuration` nests the app/window config schema. Dependencies: imports window configuration, locale, and privacy option definitions. Integration role: reused broadly in window manager and other Android state snapshots. Risks/study: mixture of deprecated and replacement fields (`locales` vs `locale_list`) suggests compatibility burden; privacy annotations affect downstream export policy, not wire shape.

## `sources/perfetto/protos/perfetto/trace/android/content/locale.proto`
Purpose: legacy locale representation. Key symbols: deprecated `LocaleProto` with language/country/variant/script. Dependencies: self-contained. Integration role: older field type retained for compatibility with deprecated configuration fields. Risks/study: whole message is deprecated, so new consumers should prefer newer string list forms where available.

## `sources/perfetto/protos/perfetto/trace/android/cpu_per_uid_data.proto`
Purpose: compressed per-UID CPU time by cluster. Key symbols: `CpuPerUidData.cluster_count`, packed `uid`, packed `total_time_ms` ordered by UID/cluster. Dependencies: self-contained. Integration role: periodic CPU attribution payload optimized for delta encoding. Risks/study: decoding depends on `cluster_count` and tuple ordering; omission of zero-delta UIDs means consumers cannot assume dense UID continuity.

## `sources/perfetto/protos/perfetto/trace/android/frame_timeline_event.proto`
Purpose: SurfaceFlinger/App frame timeline and jank analysis events. Key symbols: large `FrameTimelineEvent` `oneof` with expected/actual surface/display starts and `FrameEnd`; enums for `JankType` bitmask, severity, present type, prediction type, and fence state. Dependencies: self-contained. Integration role: reconstructs timeline slices and cross-links app frames to display frames via tokens/cookies. Risks/study: `jank_type` is an int bitmask, not repeated enum; cookies are critical correlation keys and experimental fields are explicitly non-authoritative.

## `sources/perfetto/protos/perfetto/trace/android/graphics/corner_radii.proto`
Purpose: reusable four-corner radius struct. Key symbols: `CornerRadiiProto {tl,tr,bl,br}`. Dependencies: self-contained. Integration role: shared geometry primitive across SurfaceFlinger and view/window traces. Risks/study: simple value object; no unit annotation in schema.

## `sources/perfetto/protos/perfetto/trace/android/graphics/insets.proto`
Purpose: reusable inset quad struct. Key symbols: `InsetsProto {left,top,right,bottom}`. Dependencies: self-contained. Integration role: shared by window/insets/inputmethod protos. Risks/study: no distinction between physical/logical coordinate spaces at schema level.

## `sources/perfetto/protos/perfetto/trace/android/graphics/pixelformat.proto`
Purpose: enum namespace for pixel formats. Key symbols: `PixelFormatProto.Format` with signed legacy constants and newer numeric formats. Dependencies: self-contained. Integration role: referenced by window layout params and likely other display-related protos. Risks/study: includes negative enum values; schema does not cover every Android pixel format.

## `sources/perfetto/protos/perfetto/trace/android/graphics/point.proto`
Purpose: reusable integer point struct. Key symbols: `PointProto {x,y}`. Dependencies: self-contained. Integration role: used in animation and surface/insets control protos. Risks/study: coordinate system is contextual, not encoded here.

## `sources/perfetto/protos/perfetto/trace/android/graphics/rect.proto`
Purpose: reusable integer rectangle struct. Key symbols: `RectProto {left,top,right,bottom}`. Dependencies: self-contained. Integration role: one of the most reused geometry building blocks across Android/Winscope protos. Risks/study: no invariant enforcement (`left <= right`, etc.) in schema.

## `sources/perfetto/protos/perfetto/trace/android/graphics_frame_event.proto`
Purpose: SurfaceFlinger graphics buffer lifecycle events. Key symbols: `GraphicsFrameEvent.BufferEventType`, nested `BufferEvent`, wrapper `GraphicsFrameEvent`. Dependencies: self-contained. Integration role: low-level per-buffer event stream tied to frame numbers/layers. Risks/study: if `duration_ns` is absent the event is instantaneous; event type taxonomy mixes producer, compositor, and fence stages.

## `sources/perfetto/protos/perfetto/trace/android/initial_display_state.proto`
Purpose: initial display power/brightness snapshot. Key symbols: `InitialDisplayState.display_state` and `brightness`. Dependencies: self-contained. Integration role: seeds display state context at trace start. Risks/study: `display_state` is documented as matching Android constants but is not typed with `typedef`.

## `sources/perfetto/protos/perfetto/trace/android/inputmethodeditor.proto`
Purpose: top-level trace file formats for IME client/service/manager dumps. Key symbols: three per-entry messages, three file wrapper messages with required first-field magic numbers and `real_to_elapsed_time_offset_nanos`, and nested client-side grouping. Dependencies: imports many IME/view/server protos. Integration role: Winscope-readable trace container format for IME subsystem snapshots. Risks/study: magic-number-first-field requirement is ABI-relevant for autodetection; timestamps are elapsed realtime and need offset translation for wall-clock correlation.

## `sources/perfetto/protos/perfetto/trace/android/inputmethodservice/inputmethodservice.proto`
Purpose: state dump of `InputMethodService`. Key symbols: many booleans/strings, nested `InsetsProto`, reserved field numbers 16 and 17, and embedded `EditorInfoProto`/`InputConnectionCallProto`. Dependencies: imports soft input window and inputmethod view protos. Integration role: payload inside IME trace files. Risks/study: many textual fields are stringified object dumps rather than structured submessages; reserved fields indicate schema evolution constraints.

## `sources/perfetto/protos/perfetto/trace/android/inputmethodservice/softinputwindow.proto`
Purpose: minimal persisted subset of `SoftInputWindow`. Key symbols: reserved legacy fields 1-5 and `window_state = 6`. Dependencies: self-contained. Integration role: nested component of IME service dump. Risks/study: large reserved gap suggests historical shrinkage; consumers should not assume absent old properties can return under same field numbers.

## `sources/perfetto/protos/perfetto/trace/android/kernel_wakelock_data.proto`
Purpose: compact kernel/native wakelock accounting with interning. Key symbols: `KernelWakelockData.Wakelock`, type enum, repeated newly interned definitions plus packed `wakelock_id`/`time_held_millis`, and `error_flags`. Dependencies: self-contained. Integration role: periodic wakelock usage reporting complementary to app wakelock events. Risks/study: `time_held_millis` semantics change depending on whether the wakelock was interned in the same packet; consumers must join by positional index.

## `sources/perfetto/protos/perfetto/trace/android/network_trace.proto`
Purpose: network packet tracing with optional interning and aggregation. Key symbols: `TrafficDirection`, `NetworkPacketEvent`, `NetworkPacketBundle` with `iid` or inline `ctx`, and `NetworkPacketContext`. Dependencies: self-contained. Integration role: supports both raw-ish per-packet bundles and interned context reuse. Risks/study: bundle fields can represent exact packets or aggregated summaries depending on `total_packets`/`total_duration`; `length` in `NetworkPacketEvent` is ignored when the message is used as bundle context.

## `sources/perfetto/protos/perfetto/trace/android/packages_list.proto`
Purpose: snapshot of package metadata derived from `packages.list`. Key symbols: `PackagesList.PackageInfo`, `parse_error`, `read_error`. Dependencies: self-contained. Integration role: enriches traces with package/UID/version/debuggability context. Risks/study: partial failure is representable; `uid` is `uint64` though Android UIDs are usually smaller.

## `sources/perfetto/protos/perfetto/trace/android/pixel_modem_events.proto`
Purpose: pigweed-dehydrated Pixel modem event transport plus optional token DB. Key symbols: `PixelModemEvents.events`, delta/absolute `event_time_nanos`, and non-emitted `PixelModemTokenDatabase`. Dependencies: self-contained. Integration role: keeps trace payload compact while allowing later rehydration if the token database is prepended. Risks/study: nth event must align with nth timestamp; first timestamp absolute then deltas, so decoding state matters.

## `sources/perfetto/protos/perfetto/trace/android/privacy.proto`
Purpose: custom privacy annotation extensions for fields/messages. Key symbols: `Destination`, `PrivacyFlags`, and extensions of `google.protobuf.FieldOptions`/`MessageOptions`. Dependencies: imports `google/protobuf/descriptor.proto`. Integration role: policy metadata used by producers/tools to classify exportability and regex redaction needs. Risks/study: annotations do not enforce behavior by themselves; `DEST_UNSET` is semantically treated as explicit per comments.

## `sources/perfetto/protos/perfetto/trace/android/protolog.proto`
Purpose: structured ProtoLog entries and viewer config metadata. Key symbols: `ProtoLogMessage`, `ProtoLogViewerConfig.MessageData`, `Group`; uses fixed64 `message_id`, interned string param IDs, optional stacktrace IID, and imported `ProtoLogLevel`. Dependencies: `protos/perfetto/common/protolog_common.proto`. Integration role: allows logs and their decoding tables to travel separately. Risks/study: actual message reconstruction depends on external/interned lookup tables; comments indicate optional stacktrace collection.

## `sources/perfetto/protos/perfetto/trace/android/server/animationadapter.proto`
Purpose: WM animation adapter/object graph snapshot. Key symbols: `AnimationAdapterProto`, local vs remote wrappers, spec variants (`Window`, `Move`, `Alpha`, `Rotation`), and `duration_ms` values as JS strings. Dependencies: imports `graphics/point.proto` and `view/remote_animation_target.proto`. Integration role: nested within WM/server animation-related dumps. Risks/study: `oneof` is not used for spec variants, so multiple spec submessages could technically coexist even if runtime model expects one.

## `sources/perfetto/protos/perfetto/trace/android/server/inputmethod/inputmethodmanagerservice.proto`
Purpose: state dump of `InputMethodManagerService`. Key symbols: current method/client/window IDs, many booleans, embedded `EditorInfoProto`, and reserved deprecated field 9. Dependencies: imports editor info proto. Integration role: server-side IME state payload for Winscope trace files. Risks/study: many identity fields are plain strings with implied object formatting; field reservations preserve wire compatibility.

## `sources/perfetto/protos/perfetto/trace/android/server/surfaceanimator.proto`
Purpose: snapshot of `SurfaceAnimator`. Key symbols: `SurfaceAnimatorProto` with `leash`, `animation_start_delayed`, and nested `AnimationAdapterProto`. Dependencies: imports animation adapter and surface control protos. Integration role: nested inside multiple WM/server objects needing animation state. Risks/study: compact wrapper, but semantics depend heavily on imported submessages.

## `sources/perfetto/protos/perfetto/trace/android/server/windowcontainerthumbnail.proto`
Purpose: thumbnail object snapshot for window containers. Key symbols: width/height plus nested `SurfaceAnimatorProto`. Dependencies: imports surface animator proto. Integration role: optional nested field in activity/window manager traces. Risks/study: no pixel content, only metadata and animation wrapper.

## `sources/perfetto/protos/perfetto/trace/android/server/windowmanagerservice.proto`
Purpose: the largest Android WM/Winscope schema, covering full dumps and ProtoVM-friendly patches. Key symbols: `WindowManagerServiceDumpProto`, `WindowManagerServicePatchProto`, many nested WM object protos (`DisplayContentProto`, `TaskProto`, `ActivityRecordProto`, `WindowStateProto`, `Insets*`, identifiers, policy, keyguard, display policy, etc.), many deprecated fields, privacy annotations, `typedef` annotations, and token redundancies for ProtoVM processing. Dependencies: extensive imports from app/content/graphics/view/privacy/typedef/server subtrees. Integration role: primary structured representation of WindowManager state for full dumps, incremental patches, and Winscope integration. Risks/study: high compatibility burden due to many deprecated/reserved fields; patch vs full dump shapes differ, and many child relationships are polymorphic via wrapper messages rather than strict inheritance.

## `sources/perfetto/protos/perfetto/trace/android/shell_transition.proto`
Purpose: structured shell transition lifecycle tracing. Key symbols: `ShellTransition` with many elapsed-realtime nanosecond timestamps, transaction IDs, handler/type/flags, repeated `Change`, and mapping messages `ShellHandlerMappings`/`ShellHandlerMapping`. Dependencies: imports `graphics/rect.proto`. Integration role: feeds animation/transition debugging and correlates WM-side and shell-side milestones. Risks/study: many timestamps are optional and represent different abort/merge paths; consumers must not assume a linear lifecycle.

## `sources/perfetto/protos/perfetto/trace/android/surfaceflinger_common.proto`
Purpose: shared geometry/color/input/filter primitives for SurfaceFlinger-related protos. Key symbols: `RegionProto`, `SizeProto`, `TransformProto`, `ColorProto`, `InputWindowInfoProto`, `BlurRegion`, `ColorTransformProto`, `TrustedOverlay`, `BoxShadowSettings`, `BorderSettings`. Dependencies: imports `graphics/rect.proto`. Integration role: common building blocks for layers and transaction traces. Risks/study: several deprecated corner-radius fields remain alongside newer per-corner fields; some flags/types are raw ints rather than typed enums.

## `sources/perfetto/protos/perfetto/trace/android/surfaceflinger_layers.proto`
Purpose: SurfaceFlinger layer snapshot, patch, and legacy trace-file format. Key symbols: `LayersTraceFileProto` with magic number, `LayersSnapshotProto`, ProtoVM-oriented `LayersPatchProto`, `LayerProto`, `DisplayProto`, `HwcCompositionType`, and many nested geometry/buffer structs. Dependencies: imports `surfaceflinger_common.proto`, `graphics/rect.proto`, and `graphics/corner_radii.proto`. Integration role: canonical structured SF layer tree for Winscope and incremental patch merging. Risks/study: very large schema with many deprecated fields and stringified enum-like values (`dataspace`, `pixel_format`); patches require careful delete/add/modify handling by IDs.

## `sources/perfetto/protos/perfetto/trace/android/surfaceflinger_transactions.proto`
Purpose: SurfaceFlinger transaction trace and legacy file container. Key symbols: `TransactionTraceFile`, `TransactionTraceEntry`, `TransactionState`, `LayerState`, `DisplayState`, creation/display info structs, many bitmask enums split across `ChangesLsb`/`ChangesMsb`, and nested buffer/window/color structs. Dependencies: imports `surfaceflinger_common.proto` and `graphics/rect.proto`. Integration role: captures layer/display mutations rather than final snapshots, complementing layer traces. Risks/study: `what` is a 64-bit bitmask whose symbolic meaning is partitioned across two enums; several fields are legacy/deprecated, and raw IDs/handles are central to correct interpretation.

## `sources/perfetto/protos/perfetto/trace/android/typedef.proto`
Purpose: custom field option for attaching Android IntDef/typedef names. Key symbols: extension `google.protobuf.FieldOptions.typedef = 60001`. Dependencies: imports protobuf descriptors. Integration role: documentation/descriptor metadata that downstream tooling can use to map raw ints to symbolic Android constant domains. Risks/study: this is metadata only; wire values remain unconstrained integers.

## `sources/perfetto/protos/perfetto/trace/android/user_list.proto`
Purpose: snapshot of Android user accounts. Key symbols: `AndroidUserList.UserInfo {type, uid}` and `error`. Dependencies: self-contained. Integration role: adds multi-user context to traces. Risks/study: `error` is numeric and undocumented beyond “Error number,” so consumer-side meaning must come from producer context.

## `sources/perfetto/protos/perfetto/trace/android/view/display.proto`
Purpose: enum holder for display color modes. Key symbols: `ViewDisplayProto.ColorMode`. Dependencies: self-contained. Integration role: referenced by window layout params for typed display color configuration. Risks/study: includes `COLOR_MODE_INVALID = -1`, so signed enum handling matters.

## `sources/perfetto/protos/perfetto/trace/android/view/displaycutout.proto`
Purpose: structured display cutout/waterfall inset description. Key symbols: `DisplayCutoutProto` with overall insets, per-side bounds, waterfall insets, `side_overrides`, and reserved old bounds field. Dependencies: imports `graphics/rect.proto`. Integration role: reused in display info, insets state, view root, and WM traces. Risks/study: schema reflects a newer split-bounds model; reserved field 2 preserves compatibility with older single-bounds encoding.

## `sources/perfetto/protos/perfetto/trace/android/view/displayinfo.proto`
Purpose: logical display characteristics. Key symbols: `DisplayInfoProto` width/height/app bounds/name/flags/cutout/type. Dependencies: imports `displaycutout.proto`. Integration role: nested inside WM display content dumps. Risks/study: only a subset of Android `DisplayInfo` is represented; many ints are raw and untyped.

## `sources/perfetto/protos/perfetto/trace/android/view/enums.proto`
Purpose: shared Android display and transition enums. Key symbols: `DisplayStateEnum`, `DisplayStateReason`, `TransitionTypeEnum`. Dependencies: self-contained. Integration role: reusable symbolic constants for display/power/WM transitions. Risks/study: contains negative value `TRANSIT_UNSET`, and not every consumer field in other protos is strongly typed to these enums.

## `sources/perfetto/protos/perfetto/trace/android/view/imefocuscontroller.proto`
Purpose: minimal `ImeFocusController` snapshot. Key symbols: `has_ime_focus` and deprecated served-view strings. Dependencies: self-contained. Integration role: one component of IME client-side dump groups. Risks/study: deprecated view identity fields signal migration toward less string-heavy state.

## `sources/perfetto/protos/perfetto/trace/android/view/imeinsetssourceconsumer.proto`
Purpose: IME-specific extension of generic insets source consumer state. Key symbols: nested `InsetsSourceConsumerProto`, reserved field 2, pending/hide/show request booleans. Dependencies: imports `insetssourceconsumer.proto`. Integration role: part of client-side IME tracing. Risks/study: some animation-state booleans are deprecated, so consumers should prefer `has_pending_request` and generic source consumer state.

## `sources/perfetto/protos/perfetto/trace/android/view/inputmethod/editorinfo.proto`
Purpose: subset of `EditorInfo`. Key symbols: input type/options, private IME options, package name, field ID, target user ID. Dependencies: self-contained. Integration role: shared between IME client and server traces. Risks/study: no privacy annotations despite potentially sensitive app/package context.

## `sources/perfetto/protos/perfetto/trace/android/view/inputmethod/inputconnection.proto`
Purpose: snapshot of `InputConnection` state plus structured method-call tracing. Key symbols: `InputConnectionProto`, `InputConnectionCallProto` `oneof` for getter calls, nested request/result messages, and reserved fields where actual text content was omitted. Dependencies: self-contained. Integration role: captures IME/editor interaction without persisting actual text payloads. Risks/study: privacy-driven reservations mean semantics are mostly around offsets/flags, not content; only one method call can be represented per wrapper.

## `sources/perfetto/protos/perfetto/trace/android/view/inputmethod/inputmethodmanager.proto`
Purpose: minimal `InputMethodManager` client-side snapshot. Key symbols: current ID, fullscreen mode, display, active/served state, served view strings. Dependencies: self-contained. Integration role: one nested component in IME client traces. Risks/study: served view identities are raw strings and may be unstable across producer versions.

## `sources/perfetto/protos/perfetto/trace/android/view/insetsanimationcontrolimpl.proto`
Purpose: state dump of `InsetsAnimationControlImpl`. Key symbols: cancelled/finished state, pending/current alpha/fraction, matrix/insets as strings, `shown_on_finish`. Dependencies: self-contained. Integration role: nested under `InsetsControllerProto`. Risks/study: several complex values are stringified rather than structured, limiting machine interpretation.

## `sources/perfetto/protos/perfetto/trace/android/view/insetscontroller.proto`
Purpose: snapshot of `InsetsController`. Key symbols: `state` plus repeated animation controls. Dependencies: imports `insetsstate.proto` and `insetsanimationcontrolimpl.proto`. Integration role: client-side insets/IME visibility debugging. Risks/study: controller behavior is distributed across generic state and per-animation objects.

## `sources/perfetto/protos/perfetto/trace/android/view/insetssource.proto`
Purpose: proto form of an individual `InsetsSource`. Key symbols: frame/visible frame, visible flag, `type_number`, attached insets, deprecated string `type`. Dependencies: imports insets and rect protos. Integration role: reused in both client and WM-side insets state. Risks/study: old string type and new numeric type coexist; consumers should prefer `type_number`.

## `sources/perfetto/protos/perfetto/trace/android/view/insetssourceconsumer.proto`
Purpose: client-side consumer state for an inset source. Key symbols: focus/request visibility, `InsetsSourceControlProto`, pending frames, animation state, `type_number`, deprecated string type. Dependencies: imports source control and rect protos. Integration role: generic base used directly and via IME-specific wrapper. Risks/study: numeric animation state/type fields are untyped raw ints.

## `sources/perfetto/protos/perfetto/trace/android/view/insetssourcecontrol.proto`
Purpose: proto form of an `InsetsSourceControl`. Key symbols: position, leash surface control, numeric type, deprecated string type. Dependencies: imports point and surface control protos. Integration role: links insets state to surface handles that animate/control them. Risks/study: leash identity is indirect; matching to other traces requires the `SurfaceControlProto`.

## `sources/perfetto/protos/perfetto/trace/android/view/insetsstate.proto`
Purpose: whole `InsetsState` snapshot. Key symbols: repeated `InsetsSourceProto`, display frame, display cutout. Dependencies: imports rect, display cutout, and insets source protos. Integration role: shared by view-side and WM-side insets state controllers. Risks/study: ordering of `sources` is not semantically documented here; type number inside each source is the real key.

## `sources/perfetto/protos/perfetto/trace/android/view/remote_animation_target.proto`
Purpose: proto representation of `RemoteAnimationTarget`. Key symbols: task/mode, leash/start leash, translucency, multiple bounds rects, source position, nested `WindowConfigurationProto`. Dependencies: imports window configuration, point, rect, and surface control protos. Integration role: nested in remote animation adapters for shell/WM animation tracing. Risks/study: several bounds fields are easy to confuse; comments distinguish source position from leash transform.

## `sources/perfetto/protos/perfetto/trace/android/view/surface.proto`
Purpose: enum holder for surface rotation constants. Key symbols: `SurfaceProto.Rotation`. Dependencies: self-contained. Integration role: reused by WM and display rotation fields. Risks/study: namespace-only proto.

## `sources/perfetto/protos/perfetto/trace/android/view/surfacecontrol.proto`
Purpose: lightweight `SurfaceControl` identity snapshot. Key symbols: `hash_code`, `name`, `layerId`. Dependencies: self-contained. Integration role: used throughout WM/animation/insets protos to connect logical objects to surface-layer identities. Risks/study: field naming uses `layerId` camel case unlike most schema; identity stability depends on producer behavior.

## `sources/perfetto/protos/perfetto/trace/android/view/viewrootimpl.proto`
Purpose: snapshot of `ViewRootImpl`. Key symbols: visibility/layout/drawing state, frames/insets, `WindowLayoutParamsProto`, corner radii, deprecated cutout field. Dependencies: imports rect, corner radii, display cutout, and window layout params protos. Integration role: important client-side view hierarchy root state in IME/Winscope traces. Risks/study: some complex fields remain raw strings (`last_window_insets`, `soft_input_mode`), limiting strict analysis.

## `sources/perfetto/protos/perfetto/trace/android/view/windowlayoutparams.proto`
Purpose: structured subset of `WindowManager.LayoutParams` plus provided insets metadata. Key symbols: many typed integer fields via `typedef`, nested `RotationAnimation`, `InsetsFrameProviderProto`, `InsetsSizeOverrideProto`, repeated `params_for_rotation`, and imported `PixelFormatProto.Format`/`ViewDisplayProto.ColorMode`. Dependencies: imports pixel format, insets, rect, display, typedef. Integration role: central window attributes schema reused across WM and view root dumps. Risks/study: numerous bitflag fields are raw uints with only descriptor metadata for meaning; recursion via `params_for_rotation` is noteworthy.

## `sources/perfetto/protos/perfetto/trace/android/viewcapture.proto`
Purpose: compact captured view tree for Winscope. Key symbols: `ViewCapture` with interned package/window name IDs and repeated `View` nodes carrying geometry, transforms, text/content-description IIDs, and parent relationships. Dependencies: self-contained. Integration role: serializes a UI tree snapshot without duplicating repeated strings. Risks/study: decoding requires external string interning context not visible here; tree integrity depends on IDs/parent IDs rather than nesting.

## `sources/perfetto/protos/perfetto/trace/android/windowmanager.proto`
Purpose: legacy/full-file wrapper for WM trace entries. Key symbols: `WindowManagerTraceFileProto` with first-field magic number and realtime offset, plus repeated `WindowManagerTraceEntry` carrying `elapsed_realtime_nanos`, `where`, and `WindowManagerServiceDumpProto`. Dependencies: imports `server/windowmanagerservice.proto`. Integration role: container format for full WM trace files, complementary to extension-based packets and patches. Risks/study: file autodetection depends on magic-number placement; timestamps are elapsed realtime, not generic trace clock.

## `sources/perfetto/protos/perfetto/trace/android/winscope.proto`
Purpose: descriptor-root umbrella for Winscope top-level payloads. Key symbols: `WinscopeTraceData` with optional fields for layers snapshots, transactions, shell transitions, protolog, extensions, view capture, and Android input. Dependencies: imports multiple Winscope-relevant protos including `winscope_extensions_impl.proto`. Integration role: generates a consolidated descriptor for tooling rather than defining a runtime container format alone. Risks/study: comments make clear this is descriptor-generation-oriented; field numbers become top-level extension points for tooling.

## `sources/perfetto/protos/perfetto/trace/android/winscope_extensions.proto`
Purpose: declares extension range holder for Winscope-specific extensions. Key symbols: `WinscopeExtensions` with `extensions 1 to 8`. Dependencies: self-contained. Integration role: base message extended by `winscope_extensions_impl.proto`. Risks/study: fixed extension range limits future additions unless schema evolves.

## `sources/perfetto/protos/perfetto/trace/android/winscope_extensions_impl.proto`
Purpose: concrete Winscope extensions bound onto `WinscopeExtensions`. Key symbols: `WinscopeExtensionsImpl` and eight extension fields for IME traces, viewcapture, Android input, WM entry, SF layer patch, and WM patch. Dependencies: public import of `winscope_extensions.proto` plus multiple Android/WM proto imports. Integration role: bridges legacy/full trace formats and patch messages into a unified extension-based transport. Risks/study: extension numbers are ABI-sensitive; readers need descriptors to resolve them.

## `sources/perfetto/protos/perfetto/trace/chrome/BUILD.gn`
Purpose: Chrome trace proto build definition. Important config: base Chrome proto set and `minimal_complete_@TYPE@` lite-only target for `chrome_trace_packet.proto` with explicit deps on minimal/common/config/interned/profiling/track_event protos. Dependencies: trace-level minimal/common/config subpackages. Integration role: keeps Chrome’s binary footprint smaller by isolating the minimal packet view. Risks/study: `minimal_complete_@TYPE@` is intentionally lite-only; adding deps here directly impacts Chrome linkage size.

## `sources/perfetto/protos/perfetto/trace/chrome/chrome_benchmark_metadata.proto`
Purpose: host-side telemetry benchmark metadata embedded into traces. Key symbols: benchmark/story names, tags, timestamps, run index, failure flag. Dependencies: self-contained. Integration role: annotates traces with workload provenance rather than runtime app events. Risks/study: comments explicitly say this is emitted on the host, not device-side Chrome.

## `sources/perfetto/protos/perfetto/trace/chrome/chrome_metadata.proto`
Purpose: Chrome trace metadata packet and background tracing scenario metadata. Key symbols: `ChromeMetadataPacket`, nested `FinchHash`, `BackgroundTracingMetadata`, `TriggerRule`, `HistogramRule`, `NamedRule`; combines app version/channel/package and scenario trigger data. Dependencies: self-contained. Integration role: attaches experiment/configuration context to Chrome traces. Risks/study: many values are hashes rather than human-readable strings, so interpretation needs external mapping; nested trigger metadata is only meaningful for background tracing workflows.

## `sources/perfetto/protos/perfetto/trace/chrome/chrome_trace_event.proto`
Purpose: legacy Chrome trace-event transport plus metadata/string tables/JSON subtraces. Key symbols: recursive `ChromeTracedValue`, `ChromeTraceEvent` and `Arg`, `ChromeEventBundle`, `ChromeLegacyJsonTrace`, `ChromeMetadata`, `ChromeStringTableEntry`. Dependencies: self-contained. Integration role: backward-compat path for Chrome tracing while TrackEvent becomes preferred. Risks/study: many parts are explicitly deprecated; `ChromeTracedValue` is flexible but more complex to decode than typed event protos.

## `sources/perfetto/protos/perfetto/trace/chrome/chrome_trace_packet.proto`
Purpose: minimal `TracePacket` subset for Chrome, using proto3 for unknown-field dropping speed. Key symbols: `ChromeTracePacket` fields mirror selected `TracePacket` IDs, including `chrome_events`, `clock_snapshot`, `track_event`, descriptors, config/stats, interned data, and incremental-state flags. Dependencies: imports common trace stats/config plus clock, interned_data, profiling, and track_event protos. Integration role: avoids dragging the full Perfetto trace schema into Chrome binaries while preserving field-number compatibility. Risks/study: field IDs must stay in sync with real `TracePacket`; proto3 choice is an intentional ABI/perf tradeoff around unknown field retention.

## `sources/perfetto/protos/perfetto/trace/chrome/chrome_trigger.proto`
Purpose: records named background tracing triggers. Key symbols: `ChromeTrigger {trigger_name, trigger_name_hash, flow_id}`. Dependencies: self-contained. Integration role: packet-level marker useful for scenario delimiting and filtering. Risks/study: both raw name and hash may coexist; consumers can use either depending on privacy or indexing needs.

## `sources/perfetto/protos/perfetto/trace/chrome/v8.proto`
Purpose: rich V8 code/script/function/isolate tracing schema, including raw code blobs and code-move events. Key symbols: `V8String` encodings, interned string/script/function/isolate messages, JS/internal/wasm/regexp code payloads, tier/type enums, source maps, and `V8CodeMove`. Dependencies: self-contained. Integration role: enables symbolic analysis of V8-generated code in traces, including JIT relocation and tiering. Risks/study: comments emphasize overlapping/movable code and differing encodings; consumers must track isolate scope, address ranges, and interning carefully.

## `sources/perfetto/protos/perfetto/trace/clock_snapshot.proto`
Purpose: clock-alignment snapshot schema. Key symbols: `ClockSnapshot`, nested `Clock` with `clock_id`, absolute timestamp, incremental flag, optional unit multiplier, deprecated local `BuiltinClocks`, and `primary_trace_clock`. Dependencies: imports `common/builtin_clock.proto`. Integration role: authoritative mechanism for converting event timestamps across clock domains during import. Risks/study: user-defined clock IDs are sequence-scoped; `unit_multiplier_ns` is unsupported for `primary_trace_clock`, and legacy traces may fall back differently if `primary_trace_clock` is absent.

## `sources/perfetto/protos/perfetto/trace/etw/BUILD.gn`
Purpose: ETW proto build definition. Important config: sources come from `all_protos.gni`; standalone builds generate `etw.descriptor` rooted at `etw_event_bundle.proto`. Dependencies: `perfetto.gni`, `proto_library.gni`, and `all_protos.gni`. Integration role: packages Windows ETW trace schemas into the Perfetto build. Risks/study: descriptor generation only occurs under `perfetto_build_standalone`.

## `sources/perfetto/protos/perfetto/trace/etw/all_protos.gni`
Purpose: source list for ETW protos. Key symbols: `etw_proto_names` array of three files. Dependencies: none beyond GN. Integration role: centralizes ETW proto membership for build reuse. Risks/study: trivial, but changes here alter generator coverage.

## `sources/perfetto/protos/perfetto/trace/etw/etw.proto`
Purpose: typed payload definitions for individual ETW event kinds. Key symbols: `CSwitchEtwEvent`, `ReadyThreadEtwEvent`, memory/file I/O/stack walk/disk I/O messages; several `oneof enum_or_int` patterns preserve unknown raw numeric values alongside known enums. Dependencies: self-contained. Integration role: typed event payload layer underneath generic ETW event envelopes. Risks/study: preserving both enum and raw int branches is an explicit forward-compatibility strategy; many fields mirror Windows docs closely and should be read with that semantic model.

## `sources/perfetto/protos/perfetto/trace/etw/etw_event.proto`
Purpose: generic ETW event envelope. Key symbols: `EtwTraceEvent` with common `timestamp`, `cpu`, `thread_id`, and `oneof event` for all imported ETW payload types. Dependencies: imports `etw.proto`. Integration role: per-event transport unit inside ETW bundles. Risks/study: event type discrimination depends entirely on the `oneof`; timestamp unit is not restated here.

## `sources/perfetto/protos/perfetto/trace/etw/etw_event_bundle.proto`
Purpose: bundles ETW events by CPU. Key symbols: `EtwTraceEventBundle {cpu, repeated event}`. Dependencies: imports `etw_event.proto`. Integration role: reflects ETW per-processor buffering and provides a batching container. Risks/study: comments imply events in a bundle are already synchronized per CPU buffer, but cross-CPU ordering still needs timestamp handling.

## `sources/perfetto/protos/perfetto/trace/evdev.proto`
Purpose: evdev input protocol tracing, including device inventory and live events. Key symbols: `EvdevEvent` with `InputEvent`/add/remove `oneof`, `EvdevDevice`, nested `Identifier`, `AbsInfo`, `AxisMap`, `SlotValuesMap`, and several proto `map<>` fields for capabilities/state. Dependencies: self-contained. Integration role: low-level HID tracing complementary to higher-level Android input event schemas. Risks/study: maps encode sparse state with implied zero defaults; multi-touch state is split between general axis state and `abs_mt_states`.

## `sources/perfetto/protos/perfetto/trace/extension_descriptor.proto`
Purpose: transports descriptor sets for parsing `TrackEvent` extensions. Key symbols: `ExtensionDescriptor` with `oneof` uncompressed `FileDescriptorSet` or gzip-compressed bytes, plus optional debug `file_name`. Dependencies: imports `common/descriptor.proto`. Integration role: runtime descriptor side-channel enabling dynamic extension parsing. Risks/study: compressed and uncompressed forms are mutually exclusive; comments say `file_name` is non-functional debug metadata only.

## `sources/perfetto/protos/perfetto/trace/filesystem/BUILD.gn`
Purpose: build file for filesystem-related trace protos. Important config: single `inode_file_map.proto` source. Dependencies: `proto_library.gni`. Integration role: packages inode-path mapping schema as its own trace submodule. Risks/study: minimal.

## `sources/perfetto/protos/perfetto/trace/filesystem/inode_file_map.proto`
Purpose: maps block-device inode numbers to filesystem paths. Key symbols: `InodeFileMap`, nested `Entry`, `Entry.Type`, `block_device_id`, `mount_points`, `entries`. Dependencies: self-contained. Integration role: auxiliary metadata for symbolizing/storage analysis from block traces or file references. Risks/study: multiple hardlinks are modeled as repeated `paths`; consumers should not assume one path per inode.

## `sources/perfetto/protos/perfetto/trace/ftrace/BUILD.gn`
Purpose: build definition for the large autogenerated ftrace proto set. Important config: sources come from `all_protos.gni`; standalone builds emit `ftrace.descriptor` rooted at `ftrace_event_bundle.proto`. Dependencies: `perfetto.gni`, `proto_library.gni`, and generated source list. Integration role: packages Linux kernel tracepoint schemas. Risks/study: descriptor generation gated by standalone build, similar to ETW.

## `sources/perfetto/protos/perfetto/trace/ftrace/all_protos.gni`
Purpose: authoritative source list for autogenerated ftrace protos. Key symbols: `ftrace_proto_names` array spanning generic/event bundle/stats and many subsystem-specific files. Dependencies: GN only. Integration role: build-time registry of supported tracepoint schema files. Risks/study: comment says autogenerated by `ftrace_proto_gen`; manual edits risk drift from generator output.

## `sources/perfetto/protos/perfetto/trace/ftrace/android_fs.proto`
Purpose: autogenerated schemas for Android filesystem read/write/fsync tracepoints. Key symbols: start/end event messages carrying bytes, inode, offset, path, pid, cmdline, size. Dependencies: self-contained autogenerated proto. Integration role: typed decoding of Android FS kernel tracepoints. Risks/study: schema quality depends on generator/kernel format alignment; there is no higher-level grouping here.

## `sources/perfetto/protos/perfetto/trace/ftrace/bcl_exynos.proto`
Purpose: autogenerated schema for Exynos BCL IRQ throttling events. Key symbols: `BclIrqTriggerFtraceEvent` with throttle limits and voltage/capacity fields. Dependencies: self-contained. Integration role: vendor-specific power/thermal tracepoint decoding. Risks/study: highly device-specific semantics; field meanings rely on kernel/source knowledge.

## `sources/perfetto/protos/perfetto/trace/ftrace/binder.proto`
Purpose: autogenerated Binder kernel tracepoint schemas. Key symbols: transaction/send/receive/priority/lock/alloc/command messages. Dependencies: self-contained. Integration role: low-level IPC activity decoding for traces. Risks/study: many command codes/flags are raw ints and need external Binder constant knowledge.

## `sources/perfetto/protos/perfetto/trace/ftrace/block.proto`
Purpose: autogenerated block I/O tracepoint schemas. Key symbols: many `Block*FtraceEvent` messages for bio/rq/plug/io lifecycle with device, sector, rwbs, command, and error fields. Dependencies: self-contained. Integration role: structured kernel storage I/O event decoding. Risks/study: event family is large and semantically overlapping; strings like `rwbs` encode important compact state.

## `sources/perfetto/protos/perfetto/trace/ftrace/cgroup.proto`
Purpose: autogenerated cgroup lifecycle/task-move tracepoint schemas. Key symbols: attach/mkdir/remount/rmdir/transfer/destroy/release/rename/setup messages. Dependencies: self-contained. Integration role: kernel cgroup topology and task movement tracing. Risks/study: root/id/level/path combinations define identity; no explicit hierarchical wrapper exists.

## `sources/perfetto/protos/perfetto/trace/ftrace/clk.proto`
Purpose: autogenerated clock framework tracepoint schemas. Key symbols: enable/disable/set-rate messages with clock name and rate. Dependencies: self-contained. Integration role: kernel clock tree activity tracing. Risks/study: extremely compact; meaningful analysis needs event sequencing.

## `sources/perfetto/protos/perfetto/trace/ftrace/cma.proto`
Purpose: autogenerated CMA allocation tracepoint schemas. Key symbols: alloc start/info/finish messages with counts, PFNs, errors, migration stats. Dependencies: self-contained. Integration role: memory allocator tracing for contiguous memory allocation behavior. Risks/study: PFN/page fields are raw physical-memory identifiers, so analysis is low-level.

## `sources/perfetto/protos/perfetto/trace/ftrace/compaction.proto`
Purpose: autogenerated memory compaction tracepoint schemas. Key symbols: begin/end/defer/isolate/migrate/wakeup-related messages with PFNs, node/index/order/status fields. Dependencies: self-contained. Integration role: detailed kernel MM compaction tracing. Risks/study: many closely related events require kernel compaction state-machine context to interpret correctly.

## `sources/perfetto/protos/perfetto/trace/ftrace/cpm_trace.proto`
Purpose: autogenerated `ParamSetValue` CPM trace schema. Key symbols: `ParamSetValueCpmFtraceEvent {body,value,timestamp}`. Dependencies: self-contained. Integration role: niche vendor/subsystem tracepoint decoding. Risks/study: field naming is generic and context-poor; source subsystem knowledge is needed.

## `sources/perfetto/protos/perfetto/trace/ftrace/cpuhp.proto`
Purpose: autogenerated CPU hotplug tracepoint schemas. Key symbols: enter/exit/multi-enter/latency/pause messages with CPU, idx/state, target, time. Dependencies: self-contained. Integration role: traces CPU online/offline orchestration. Risks/study: `idx`/`state` numeric semantics are kernel-internal.

## `sources/perfetto/protos/perfetto/trace/ftrace/cros_ec.proto`
Purpose: autogenerated ChromeOS EC sensor hub trace schema. Key symbols: `CrosEcSensorhubDataFtraceEvent` timestamps and sensor IDs. Dependencies: self-contained. Integration role: device-specific sensor timing tracing. Risks/study: several timestamps/deltas need producer-side clock understanding.

## `sources/perfetto/protos/perfetto/trace/ftrace/dcvsh.proto`
Purpose: autogenerated DCVSH frequency event schema. Key symbols: `DcvshFreqFtraceEvent {cpu,freq}`. Dependencies: self-contained. Integration role: vendor CPU frequency tracing. Risks/study: no unit comment; meaning is external.

## `sources/perfetto/protos/perfetto/trace/ftrace/devfreq.proto`
Purpose: autogenerated devfreq trace schema. Key symbols: `DevfreqFrequencyFtraceEvent` with device name, new/previous freq, busy/total time. Dependencies: self-contained. Integration role: device-frequency governor tracing. Risks/study: time counters need subsystem interpretation to derive utilization.

## `sources/perfetto/protos/perfetto/trace/ftrace/dma_fence.proto`
Purpose: autogenerated DMA fence lifecycle trace schemas. Key symbols: init/emit/signaled/wait start/wait end events with context, driver, seqno, timeline. Dependencies: self-contained. Integration role: GPU/display sync primitive tracing. Risks/study: correlation depends on `(context, seqno, timeline)` tuples rather than a single ID.

## `sources/perfetto/protos/perfetto/trace/ftrace/dmabuf_heap.proto`
Purpose: autogenerated dma-buf heap stats schema. Key symbols: `DmaHeapStatFtraceEvent {inode,len,total_allocated}`. Dependencies: self-contained. Integration role: memory allocator usage tracing for dma-buf heaps. Risks/study: inode-based identity may need separate mapping for human-readable heap names.

## `sources/perfetto/protos/perfetto/trace/ftrace/dpu.proto`
Purpose: autogenerated DPU/display tracepoint schemas. Key symbols: trace mark write, DSI rx/tx, underrun, vblank IRQ enable, and frame timeout/missing events. Dependencies: self-contained. Integration role: low-level display pipeline/vendor diagnostics. Risks/study: highly hardware-specific; some payloads are opaque bytes buffers.

## `sources/perfetto/protos/perfetto/trace/ftrace/drm.proto`
Purpose: autogenerated DRM vblank event schemas. Key symbols: `DrmVblankEventFtraceEvent` and delivered variant. Dependencies: self-contained. Integration role: graphics/display timing tracing. Risks/study: timestamps and sequence numbers need event ordering context.


