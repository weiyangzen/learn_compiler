## `sources/perfetto/src/tracing/test/api_test_support.cc`
Test-only bridge from public API tests into internal tracing machinery. Key symbols are `SystemService` lifecycle helpers, muxer test knobs (`SyncProducers`, `SetBatchCommitsDuration`, `DisableReconnectLimit`, `EnableDirectSMBPatching`), temp-file creation, and `TracingMuxerImplInternalsForTest`; dependencies are `TracingMuxerImpl`, buildflags, and `TestHelper` under IPC. Main risks are heavy `reinterpret_cast` access to singleton internals, global `g_system_service` state, and platform-specific temp-file behavior.

## `sources/perfetto/src/tracing/test/api_test_support.h`
Public-facing test shim intentionally avoiding non-public includes so integration tests can stay honest about API boundaries. It exposes `SystemService`, temp-file helpers, and templated TLS/reset helpers (`DataSourceInternalForTest`, `TracingMuxerImplInternalsForTest`); study this as the contract surface for tests that need internal behavior without pulling internal headers.

## `sources/perfetto/src/tracing/test/fake_packet.cc`
Implements synthetic packet/chunk builders for low-level tracing buffer tests. `FakePacketFragment` encodes varint size headers carefully around 127/128/129-byte edge cases, while `FakeChunk` assembles chunk payloads and forwards them into `TraceBuffer::CopyChunkUntrusted`; risks are ABI-coupling to `SharedMemoryABI`, fixed size assumptions (`<= 4096`), and tests depending on precise header math.

## `sources/perfetto/src/tracing/test/fake_packet.h`
Declares helpers for constructing malformed or synthetic tracing payloads without real protobuf writers. Important symbols are `FakePacketFragment` and `FakeChunk`; integration role is exercising `TraceBuffer`/shared-memory ingestion paths, especially packet counts, flags, padding, and UID/PID metadata.

## `sources/perfetto/src/tracing/test/mock_consumer.cc`
High-level gMock-based consumer harness that turns async `TracingService::ConsumerEndpoint` callbacks into checkpoint-driven waits on `base::TestTaskRunner`. It covers connect/disconnect, tracing enable/disable, flush, readback decoding into `protos::gen::TracePacket`, stats, observable events, and attach/detach; risks are expectation ordering fragility and reliance on task-runner progress for destructor-time disconnect checks.

## `sources/perfetto/src/tracing/test/mock_consumer.h`
Consumer test double API wrapping the real `Consumer` interface with convenience waits and gMock hooks. The notable design detail is the pointer-based `OnTraceData` mock workaround for move-only packet vectors; this file is the reusable consumer harness for service/integration tests.

## `sources/perfetto/src/tracing/test/mock_producer.cc`
Producer-side test harness around `TracingService::ProducerEndpoint`, with helpers for registration, track-event descriptors, trace writers, lifecycle waits, and flush expectations. It records enabled data sources in `data_source_instances_` from `SetupDataSource`/`StartDataSource`, and can auto-flush writers then optionally reply via `NotifyFlushComplete`; key risk is tight coupling to callback order and config semantics.

## `sources/perfetto/src/tracing/test/mock_producer.h`
Declares the reusable producer gMock wrapper and its state bookkeeping (`EnabledDataSource`). Integration role is simplifying service tests that need producer lifecycle control, trace writer creation, and flush orchestration without reimplementing `Producer`.

## `sources/perfetto/src/tracing/test/mock_producer_endpoint.h`
Pure mock of the `TracingService::ProducerEndpoint` interface. It is useful for unit tests above the service boundary; the surface includes registration, commit, shared-memory access, flush/data-source notifications, triggers, and sync, so it covers most producer-service ABI touchpoints.

## `sources/perfetto/src/tracing/test/platform_unittest.cc`
Unit test validating that `Platform` thread-local storage is truly per-thread and destroyed on thread exit. It uses a fake `TraceWriterBase` destructor as a sentinel inside `internal::TracingTLS`; this directly exercises the thread-exit/TLS-dtor contract that `virtual_destructors.cc` relies on.

## `sources/perfetto/src/tracing/test/proxy_producer_endpoint.cc`
Implements a nullable forwarding `ProducerEndpoint` wrapper. Every method simply drops the call if `backend_` is null or forwards otherwise; integration role is fault-injection or delayed binding in tests, with the main risk being silent no-op behavior masking missing wiring.

## `sources/perfetto/src/tracing/test/proxy_producer_endpoint.h`
Declares the proxy endpoint used to swap a real backend in and out without changing call sites. Important detail: ownership stays external (`backend_` is raw), so lifetime discipline is entirely on tests.

## `sources/perfetto/src/tracing/test/test_shared_memory.cc`
Tiny implementation file for `TestRefSharedMemory`. It only returns the borrowed `start_` and `size_`, emphasizing that this class is a non-owning shared-memory view for tests.

## `sources/perfetto/src/tracing/test/test_shared_memory.h`
Test shared-memory helpers: `TestSharedMemory` aliases `InProcessSharedMemory`, and `TestRefSharedMemory` wraps another `SharedMemory` without ownership. Integration role is simulating multiple components seeing the same underlying memory without real OS shared-memory setup; risk is dangling references if the underlying memory dies first.

## `sources/perfetto/src/tracing/test/traced_value_test_support.cc`
Utility for decoding serialized `DebugAnnotation` protos into a compact JSON-like string for assertions. `WriteAsJSON` walks scalar, dict, array, and pointer fields recursively; this is test support only, and output is deliberately approximate rather than strict JSON.

## `sources/perfetto/src/tracing/test/tracing_integration_test.cc`
End-to-end IPC tracing tests covering producer/consumer/service interaction, buffer readback, trace stats, file output, disconnect errors, and SMB scraping on flush. It wires `ServiceIPCHost`, IPC clients, sockets, trace writers, and generated protos together; key risks are async expectation timing, OS-specific clock packet assumptions, and duplicated local mock types instead of the reusable harnesses.

## `sources/perfetto/src/tracing/test/tracing_module.cc`
Test module for track-event category registration and macro behavior across namespaces and translation units. It defines static storage for `tracing_module` and `tracing_extra`, emits events under multiple namespace-selection modes, exposes session-observer and incremental-state hooks, and includes tiny functions used to inspect tracing codegen/instruction overhead; main risk is that behavior is macro-heavy and compile-time sensitive.

## `sources/perfetto/src/tracing/test/tracing_module.h`
Public header for the tracing test module, intentionally avoiding non-client API includes. It declares category initialization, session observer hooks, event emitters, incremental-state access, and code-size probe functions; this is the API used by tests validating SDK-facing track-event behavior.

## `sources/perfetto/src/tracing/test/tracing_module2.cc`
Second translation unit sharing the same category registry from `tracing_module_categories.h`. Its only job is proving one category list works across compilation units, so `EmitTrackEvents2` mirrors the first module’s event patterns.

## `sources/perfetto/src/tracing/test/tracing_module3.cc`
Compatibility test for deprecated namespacing via `PERFETTO_TRACK_EVENT_NAMESPACE`. It defines categories and static storage under `deprecated_ns`, registers `deprecated_ns::TrackEvent`, then emits an event; useful when auditing macro backward compatibility.

## `sources/perfetto/src/tracing/test/tracing_module_categories.h`
Category-definition header for the external tracing test module. It enables legacy trace events, defines a primary category set in namespace `tracing_module`, and a secondary namespaced set with custom linkage attrs in `tracing_extra`; this file is central to compile-time category-registry tests.

## `sources/perfetto/src/tracing/trace_writer_base.cc`
Out-of-line destructor definition for `TraceWriterBase`. The comment matters: this must live in its own translation unit because the type belongs to a separate target (`src/public:common`), so it is partly about link/layout hygiene rather than behavior.

## `sources/perfetto/src/tracing/traced_proto_unittest.cc`
Unit tests for `TracedProto` field-writing helpers over scalar, repeated, nested, pointer, and `unique_ptr` inputs, plus custom `TraceFormatTraits`. It validates that wrapper APIs (`Set`, `AppendValue`, `AppendFrom`, `WriteTracedProtoField`) serialize to the expected generated protobufs and interoperate with debug annotations.

## `sources/perfetto/src/tracing/traced_value.cc`
Core implementation of `TracedValue`, `TracedDictionary`, and `TracedArray`, which map C++ values into `DebugAnnotation` pbzero messages. Important behaviors include move-only scoped writing, DCHECK-enforced parent/child sequencing, pointer serialization, dict/array nesting, and optional event-context-based interning of proto type names; main risks are misuse of moved scopes and reliance on debug-only checks for structural correctness.

## `sources/perfetto/src/tracing/traced_value_unittest.cc`
Comprehensive behavioral and trait-resolution test suite for `TracedValue`. It covers type support static asserts, container support, user-defined conversions, fallback formatting, scope misuse death tests, typed-proto embedding, and key handling; this is the best study entry point for supported serialization semantics.

## `sources/perfetto/src/tracing/tracing.cc`
Top-level tracing runtime control: initialization, shutdown/reset, session creation, startup tracing, trigger activation, and blocking wrappers over async session APIs. Key state is global `g_was_initialized` guarded by `InitializedMutex`; integration depends on `TracingMuxerImpl`, `TrackRegistry`, `TrackEventInternal`, and wait primitives, with risks around process-global state and correct one-time init semantics.

## `sources/perfetto/src/tracing/tracing_policy.cc`
Only provides the out-of-line virtual destructor for `TracingPolicy`. This is ABI/linkage housekeeping for an interface type.

## `sources/perfetto/src/tracing/track.cc`
Implements track descriptor serialization and the `TrackRegistry`. Important symbols are `Track`, `ProcessTrack`, `ThreadTrack`, `NamedTrack`, `CounterTrack`, and `internal::TrackRegistry`; dependencies include procfs, thread naming, FNV hashing, UUID generation, and pbzero/gen descriptors. Major risks are OS-specific metadata collection (`/proc/self/*`), process-UUID stability assumptions, and registry state being global and mutex-protected.

## `sources/perfetto/src/tracing/track_event_category_registry.cc`
Implements dynamic-category normalization and per-instance category enable bits. `Category::FromDynamicCategory` tags `disabled-by-default-*` as `"slow"`, while `TrackEventCategoryRegistry::{Enable,Disable}CategoryForInstance` update atomic bitmasks with release ordering; this is low-level category gating infrastructure.

## `sources/perfetto/src/tracing/track_event_legacy.cc`
Legacy event compatibility logic. `legacy::ConvertThreadId` is an unreachable DCHECK path for the current-thread sentinel, and `internal::LegacyTraceId::Write` maps legacy ID/scope/flow flags onto the modern protobuf fields, including local-ID mangling with `ProcessTrack::Current().uuid` to avoid collisions.

## `sources/perfetto/src/tracing/track_event_state_tracker.cc`
Stateful decoder for trace packets into higher-level track-event callbacks. It maintains per-sequence incremental state (interned names/categories, default track, clocks, open slice stack), updates it from packet metadata, reconstructs timestamps/durations, and notifies a `Delegate`; key risks are sequence ordering assumptions, partial support (`COUNTER` ignored), and careful handling of incremental-state resets while slices are open.

## `sources/perfetto/src/tracing/virtual_destructors.cc`
Central TU for pure-virtual destructor definitions in the public tracing target, plus a specialized `TracingTLS` destructor. The critical behavior is setting `is_in_trace_point = true` during TLS teardown to prevent trace re-entry from destructor-triggered flush/unregister work on thread exit.

## `sources/perfetto/src/websocket_bridge/BUILD.gn`
GN targets for the websocket bridge. `source_set("lib")` depends on base HTTP/socket support plus default tracing socket selection, and `executable("websocket_bridge")` adds the `main`; this cleanly splits reusable bridge logic from the entrypoint.

## `sources/perfetto/src/websocket_bridge/websocket_bridge.cc`
Implements a local websocket-to-socket bridge for Perfetto UI or ADB traffic. `WSBridge` accepts websocket handshakes on `/traced` and `/adb`, opens a blocking outbound socket then flips it nonblocking, forwards bytes both ways, and enforces an allowed-origin list from defaults, buildflag config, and `--http-additional-cors-origins`; risks are localhost-only but still security-sensitive CORS policy, silent passthrough of raw bytes, linear websocket lookup by socket, and hardcoded port `8037`.

## `sources/perfetto/src/websocket_bridge/websocket_bridge.h`
Minimal public entry declaration for the bridge executable/library boundary. The only symbol is `WebsocketBridgeMain`, exported so other tools can invoke it without pulling a `main()` symbol.

## `sources/perfetto/src/websocket_bridge/websocket_bridge_main.cc`
Dedicated `main()` wrapper that calls `perfetto::WebsocketBridgeMain`. Its role is purely linkage/packaging so other binaries can reference bridge logic without duplicate `main`.

## `sources/perfetto/test/BUILD.gn`
Main test/build manifest for Perfetto integration tests, fuzzers, helpers, examples, and benchmarks. Important configuration gates are `enable_perfetto_integration_tests`, `enable_perfetto_benchmarks`, `enable_perfetto_traced_probes`, Android/Chromium conditionals, and `data_deps` on built tools; this file shows how tracing test utilities are composed and where platform-specific coverage lives.

## `sources/perfetto/test/android_integrationtest.cc`
Android-only end-to-end test for the `android.power` data source. It starts required services/producers, enables tracing with serialized `AndroidPowerConfig`, waits for completion, and asserts battery packets exist with sane capacity bounds; integration relies on `TestHelper` and generated config/trace protos.

## `sources/perfetto/test/android_test_utils.cc`
Android test process/app orchestration helpers built around shell commands and task-runner polling. It checks build properties, finds/runs/stops apps with `pgrep`, `am start`, and `am force-stop`, and uses repeated delayed tasks to wait for desired process state; main risks are shell-command dependence, polling flakiness, and device-environment assumptions.

## `sources/perfetto/test/android_test_utils.h`
Declarations for Android test helpers. The surface covers build-type queries, process lookup, and async app lifecycle waits used by Android integration tests.

## `sources/perfetto/test/benchmark_main.cc`
Single-purpose benchmark entrypoint. It just expands `BENCHMARK_MAIN()` for Google Benchmark-based Perfetto benchmarks.

## `sources/perfetto/test/client_api_example.cc`
Public-SDK example program, also used to validate the amalgamated SDK build. It defines `MyDataSource`, demonstrates setup/start/stop hooks, config decoding (`GpuCounterConfig`), async stop handling, trace emission with `TraceContext`, registration via `DataSourceDescriptor`, and periodic packet writing; risks/study notes: it intentionally loops forever, uses only public headers, and is a good reference for consumer-facing tracing API shape rather than internal mechanics.
