## `sources/perfetto/protos/third_party/android/frameworks/base/proto/tracing/BUILD.gn`
- Purpose: defines a generated Perfetto proto target for Android `frameworks/base` TrackEvent extensions.
- Key config: imports `proto_library.gni`; target name is parameterized as `frameworks_base_track_event_@TYPE@`, so the same GN template likely emits multiple backend variants.
- Inputs/deps: compiles only `frameworks_base_track_event.proto`; `public_deps` exposes the core TrackEvent proto target at `perfetto/trace/track_event:@TYPE@`.
- Integration role: this is the build-system bridge that makes the Android framework extension schema consumable anywhere the base TrackEvent schema is already linked.
- Risks: the `@TYPE@` substitution and relative path depth are brittle; incorrect target naming or moved directories will break generation rather than runtime.
- Study note: compare with the parallel `frameworks/native` BUILD to see the split between Android framework-owned and native-owned extension ID ranges.

## `sources/perfetto/protos/third_party/android/frameworks/base/proto/tracing/frameworks_base_track_event.proto`
- Purpose: adds Android framework-specific typed payloads onto `perfetto.protos.TrackEvent` via `proto2` extensions under package `com.android.internal`.
- Important symbols: many event payload messages (`AndroidMessageQueue`, `AndroidJobSchedulerJob`, `AndroidBroadcastEvent`, `AndroidProcess*`, `AndroidServiceStateChangedEvent`, `AndroidProviderStateChangedEvent`) plus enums mirroring Android runtime/framework states.
- ABI/schema details: `FrameworksBaseTrackEvent` extends `TrackEvent` in the 2004-2016 range, with comments documenting usable IDs, ownership, and next ID. This is the critical compatibility surface.
- Dependencies: `import public "protos/perfetto/trace/track_event/track_event.proto"`; consumers must already understand Perfetto TrackEvent extension decoding.
- Integration role: acts as the Android framework “source-of-truth mirror” for Perfetto typed trace payloads, especially process lifecycle, broadcasts, freezer, binder death, jobs, and bitmap/message queue instrumentation.
- Risks: many fields intentionally use raw `int32`/`int64` instead of enums/bools for compatibility or historical reasons (`mutable_pixels`, bitfields, stop reasons), so downstream decoders must not over-assume semantics. Comments note some fields are only valid in specific states.
- Study notes: field comments frequently encode lifecycle validity constraints and provenance; extension ID `2007` is explicitly reserved for `frameworks/native`, showing cross-repo coordination pressure.

## `sources/perfetto/protos/third_party/android/frameworks/native/tracing/BUILD.gn`
- Purpose: build target for Android `frameworks/native` TrackEvent extensions.
- Key config: uses the same `perfetto_proto_library` GN template pattern as the framework/base target, with `frameworks_native_track_event_@TYPE@`.
- Inputs/deps: compiles `frameworks_native_track_event.proto`; exports a public dependency on core TrackEvent.
- Integration role: isolates native-platform trace extensions into a separate target and namespace while still plugging into the same Perfetto TrackEvent extension mechanism.
- Risks: same path and substitution fragility as the `frameworks/base` rule; consumers must link both targets if they need both extension families.
- Study note: the split is reflected both in GN and in extension-number ownership comments inside the proto.

## `sources/perfetto/protos/third_party/android/frameworks/native/tracing/frameworks_native_track_event.proto`
- Purpose: defines native Android tracing payloads, mainly SurfaceFlinger workload metadata plus a few historical string extensions.
- Important symbols: `AndroidSurfaceFlingerWorkload` with nested `Source`, `Summary`, `Timings` (`SfCpu`, `Hwc`, `Re`, `Skia`), and `Stats`; `AndroidFrameworksNativeTrackEvent` extension block.
- ABI/schema details: extends `TrackEvent` using historical IDs `2001-2003`, `2007`, with comments documenting the allowed ranges and that `2100` is next. The nested timing fields are stable numeric slots for workload breakdowns.
- Dependencies: only the core Perfetto TrackEvent proto is imported publicly.
- Integration role: captures graphics/composition pipeline work submitted by SurfaceFlinger, complementing the framework/base process and scheduler events.
- Risks: comments indicate some IDs predate the base/native split, so ownership history matters for compatibility. Timing fields are sparse and semantically layered; consumers must distinguish SF CPU, HWC, RenderEngine, and Skia timing buckets correctly.
- Study note: this file is much narrower than the framework/base proto and is effectively the owner of the `surfaceflinger_workload` extension field referenced there.

## `sources/perfetto/protos/third_party/chromium/BUILD.gn`
- Purpose: top-level GN definition for Chromium Perfetto typed-event protos and derived descriptor artifacts.
- Key config: `perfetto_proto_library("@TYPE@")` compiles `chrome_track_event_sources`; exports TrackEvent as a public dep; emits `chrome_track_event.descriptor` rooted at `chrome_track_event_descriptor_source`.
- Descriptor tooling: `protozero_descriptor_diff("extension_descriptor")` subtracts core `trace.descriptor` from Chrome’s descriptor to produce `chrome_track_event_extension.descriptor`.
- Dependencies: imports `perfetto.gni`, `proto_library.gni`, `protozero_descriptor_diff.gni`, and `sources.gni`.
- Integration role: supports both codegen and descriptor-based tooling, especially trace processor/importer codegen via `generator_visibility`.
- Risks: descriptor diffing assumes the minuend/subtrahend relationship stays aligned; adding sources without updating `sources.gni` or wrapper import coverage can silently skew descriptor contents.
- Study note: this file is the build counterpart to Chrome’s large `TrackEvent` extension surface and the descriptor pipeline likely feeds Perfetto-side parsing/generation.

## `sources/perfetto/protos/third_party/chromium/chrome_enums.proto`
- Purpose: standalone Chromium enum catalog for typed trace payloads.
- Important symbols: `ProcessType` and `ThreadType`, both mapped to Chromium-specific runtime categories rather than generic Perfetto process/thread labels.
- ABI/schema details: `proto2`, package `perfetto.protos.chrome_enums`; enum values are explicit and dense enough that renumbering would be a breaking change.
- Dependencies: none in-file; designed to be imported by wrapper/descriptor generation and by code that wants shared enum definitions.
- Integration role: keeps large shared enums separate from `chrome_track_event.proto`, reducing churn in the main extension proto and allowing descriptor generation to include both files.
- Risks: comment notes C++ protobuf enum names flatten into the containing namespace, so name collisions are a practical codegen concern.
- Study note: this file is source-listed separately, but the descriptor is rooted through the import wrapper rather than generated directly from both files.

## `sources/perfetto/protos/third_party/chromium/chrome_track_event.proto`
- Purpose: Chromium’s main Perfetto TrackEvent extension schema; it is the dominant typed event surface in this subset.
- Important symbols: hundreds of message/enum types covering browser process model, rendering/navigation state, input latency, graphics pipeline, scheduler state, Android/Windows/Linux/macOS media/rendering diagnostics, WebView startup, APC-related telemetry, and more; final extension carrier is `ChromeTrackEvent`.
- ABI/schema details: `proto2`, package `perfetto.protos`, with `extend TrackEvent` IDs `1000-1082` and `reserved 1045`; many messages/enums include `reserved`, `deprecated`, `Next ID`, and “must be kept in sync” comments that are the real compatibility contract.
- Dependencies: public imports of `track_event.proto`, `debug_annotation.proto`, and `source_location.proto`; many types embed `DebugAnnotation` and recursive/nested Chrome-specific messages.
- Integration role: this is the schema layer that lets Chrome emit strongly-typed Perfetto trace events instead of opaque annotations, spanning browser, renderer, compositor, media, UI, and platform integrations.
- Risks: very high schema-coupling to Chromium internals. Numerous comments say values must mirror external enums/mojom/histogram metadata; drift will corrupt semantic decoding without compilation failures. Deprecated fields remain present for old trace compatibility.
- Study notes: focus first on the `ChromeTrackEvent` extension block and high-value families (`EventLatency`, `ChromeGraphicsPipeline`, `RenderFrameHost`/navigation/site-instance graph, compositor scheduler state). Many nested messages are diagnostic mirrors of internal structs rather than standalone domain models.

## `sources/perfetto/protos/third_party/chromium/chrome_track_event_import_wrapper.proto`
- Purpose: wrapper proto used only to import all Chrome track-event proto sources into a single descriptor root.
- Important symbols: public imports of `chrome_enums.proto` and `chrome_track_event.proto`.
- Dependencies: no package or messages; depends entirely on the imported files.
- Integration role: solves the “single root source for descriptor generation” problem documented in `sources.gni` and used by Chromium `BUILD.gn`.
- Risks: if a new source proto is added to `chrome_track_event_sources` but not imported here, descriptor generation becomes incomplete.
- Study note: this file exists for tooling, not runtime schema design.

## `sources/perfetto/protos/third_party/chromium/optimization_guide/actions_data.proto`
- Purpose: defines Chromium Optimization Guide action/execution protocol for browser-agent style interaction, task control, observations, and results.
- Important symbols: action oneofs (`Action`, `Actions`), concrete actions (`ClickAction`, `TypeAction`, `ScrollAction`, tab/window/media/navigation/login/form/script-tool actions), result carriers (`ActionsResult`, `BrowserStartTaskResult`), observation models (`WindowObservation`, `TabObservation`), and task/security metadata (`TaskMetadata`, `SecurityMetadata`).
- ABI/schema details: `edition = "2023"`, `option optimize_for = LITE_RUNTIME`, explicit field presence on nearly all singular fields, extensive `Next ID` comments, and several reserved/deprecated slots. This is a wire protocol, not just an internal struct dump.
- Dependencies: imports `components/optimization_guide/proto/features/common_quality_data.proto`; reuses many shared types such as `Coordinate`, `DocumentIdentifier`, `AnnotatedPageContent`, `AgentContainerConfig`, `PageMetadata`, `ScriptToolResult`.
- Integration role: models an end-to-end browser actuation loop: start task, send actions, collect observations/screenshots/APC, return latency and tool results, and enforce origin/capability policies.
- Risks: because action routing depends on IDs (`tab_id`, `window_id`, DOM/content node IDs, document tokens), stale observations can invalidate later actions. Security semantics are partially encoded in comments, especially first-turn-only handling of `agent_container_config`.
- Study notes: the most important join points are `ActionTarget`, `DocumentIdentifier`, `ActionsResult.TabObservation`, and the reuse of APC types from `common_quality_data.proto`. Explicit presence matters for distinguishing unset vs intentionally-empty values.

## `sources/perfetto/protos/third_party/chromium/optimization_guide/common_quality_data.proto`
- Purpose: shared schema library for Optimization Guide “quality data,” especially Annotated Page Content, accessibility snapshots, autofill/form metadata, frame/document identity, agent-container rules, and related enums.
- Important symbols: `AnnotatedPageContent` and its tree (`ContentNode`, `ContentAttributes`, `Geometry`, `InteractionInfo`, `FrameData`, `DocumentIdentifier`, `PopupWindow`), accessibility snapshot types (`AXTreeUpdate`, `AXNodeData`, AX enums), page/form/media/tool metadata, and policy/config types (`AgentContainerConfig`, `LocationRule`, `RuleMetadata`).
- ABI/schema details: `edition = "2023"`, `LITE_RUNTIME`, explicit field presence broadly used, many enums with large stable value sets, multiple deprecated/reserved fields, and several comments tying values to Mojo/Blink/Autofill definitions.
- Dependencies: standalone within this subset, but clearly designed as a shared import base for `actions_data.proto` and other Optimization Guide features.
- Integration role: provides the observation vocabulary that browser-agent actions target and that results return. It also encodes security scoping and actuation rules for agent execution.
- Risks: extremely broad schema with many “must stay in sync” relationships to Chromium internals. Coordinate spaces differ across fields (`viewport` DIPs vs physical pixels vs page coordinates), which is a practical integration hazard for action execution and screenshot redaction.
- Study notes: prioritize `AnnotatedPageContent`, `DocumentIdentifier`, `Geometry`, `InteractionInfo`, `FrameData`, and `AgentContainerConfig` for understanding cross-file behavior. Many enums are exhaustive mirrors of accessibility/autofill systems and are mostly reference data.

## `sources/perfetto/protos/third_party/chromium/sources.gni`
- Purpose: central source list and descriptor-root selection for Chromium typed-event proto generation.
- Important symbols: `chrome_track_event_sources` currently lists `chrome_enums.proto` and `chrome_track_event.proto`; `chrome_track_event_descriptor_source` points to the import wrapper.
- Dependencies: consumed by `third_party/chromium/BUILD.gn`.
- Integration role: prevents duplication between build definitions and descriptor-generation setup.
- Risks: the comment makes the maintenance rule explicit: adding a new proto requires updating this list, and if multiple files exist the wrapper must stay current too.
- Study note: this file is small but operationally important because build/descriptor skew starts here.

## `sources/perfetto/protos/third_party/pprof/BUILD.gn`
- Purpose: defines Perfetto proto generation for the third-party `pprof` profile schema.
- Key config: `perfetto_proto_library("@TYPE@")` with explicit `proto_generators = [ "zero", "cpp" ]`, source `profile.proto`, and descriptor emission to `profile.descriptor`.
- Dependencies: imports `proto_library.gni`; no extra public deps are shown here.
- Integration role: unlike the Android/Chrome extension targets, this one appears to package a standalone profile schema for both protozero and C++ consumption plus descriptor tooling.
- Risks: generator list is more opinionated here; changing supported generators affects downstream binary/tooling users directly. The actual schema is not shown, so only the build surface is visible.
- Study note: compare with other BUILD files to see that this target is descriptor-first and codegen-explicit rather than just extending TrackEvent.
