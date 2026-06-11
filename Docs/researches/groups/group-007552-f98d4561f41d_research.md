## `sources/perfetto/src/traced/probes/system_info/system_info_data_source.cc`
- Purpose: emits a one-shot `linux.system_info` trace payload at `Start()`, primarily CPU metadata and, when enabled, IRQ ID-to-name mappings parsed from `/proc/interrupts`.
- Important symbols: `InterruptMapping`; `ReadInterruptMappings()`; static `descriptor`; `SystemInfoDataSource::Start()`, `Flush()`, `ReadCpuInfo()`, `ReadFile()`. Config flag `include_irq_mapping_` comes from `config.system_info_config().irq_names()`.
- Dependencies: `base::ReadCpuInfo`, `CpuFreqInfo`, sysfs `/sys/devices/system/cpu/cpu*/cpu_capacity`, `/proc/interrupts`, and pbzero trace protos (`cpu_info`, `interrupt_info`, `trace_packet`).
- Integration role: bridges OS-exposed CPU/IRQ state into Perfetto packets via `TraceWriter`; CPU info is always attempted, IRQ mapping is optional and written as a second packet.
- Risks: parser is heuristic and Linux-format-sensitive; unknown interrupt row shapes are skipped or fall back to last token; `packet->Finalize()` is explicit for CPU packet but not for the IRQ packet, relying on handle/destructor semantics not shown here; repeated `ReadFile` per CPU may be relatively expensive.
- Study notes: ARM ID fields are only emitted when all five ARM-specific optionals are present; partial ARM metadata only logs a debug message. Feature bits are emitted only when nonzero.

## `sources/perfetto/src/traced/probes/system_info/system_info_data_source.h`
- Purpose: declares the probe data source wrapper for system info collection.
- Important symbols: `SystemInfoDataSource`, `descriptor`, overridable `ReadCpuInfo()` and `ReadFile()` for tests, members `writer_`, `cpu_freq_info_`, `include_irq_mapping_`.
- Dependencies: `ProbesDataSource`, `TraceWriter`, `CpuFreqInfo`, `base::CpuInfo`, `DataSourceConfig`.
- Integration role: narrow interface layer between traced probe lifecycle (`Start`, `Flush`) and OS readers.
- Risks: interface is intentionally minimal; file reading and CPU parsing are virtual only for testing, not abstraction/general extension.

## `sources/perfetto/src/traced/probes/system_info/system_info_data_source_unittest.cc`
- Purpose: validates CPU packet serialization and `/proc/interrupts` parsing across ARM- and x86-style layouts.
- Important symbols/config: `TestSystemInfoDataSource` mocks `ReadCpuInfo`/`ReadFile`; fixtures use `TraceWriterForTesting` and `CpuFreqInfoForTesting`; `MakeIrqNamesConfig()` enables IRQ output.
- Dependencies: generated `gen` protos for decoding packets, gMock expectations, CPU feature allowlist constants.
- Integration role: documents expected protobuf shape and parser behavior, including trigger-token anchoring, fallback naming, skipped pseudo IRQs, capacity/frequency/ARM ID population.
- Risks highlighted by tests: parser intentionally ignores malformed or nonnumeric lines; CPU feature bits are allowlist-driven and only specific mock features (`mte`, `mte3`) are asserted.
- Study notes: tests imply `Start()` writes multiple packets when IRQ names are enabled and that consumers must search packet stream rather than assume packet order by type.

## `sources/perfetto/src/traced/probes/user_list/BUILD.gn`
- Purpose: GN target definition for the Android user-list probe and its unit tests.
- Important configuration: `source_set("user_list")` builds `user_list_data_source.{cc,h}`; `perfetto_unittest_source_set("unittests")` builds `user_list_unittest.cc`.
- Dependencies: tracing core, probe `data_source`, Android config/trace protos (`zero`/`cpp`), base utilities, traced extension headers.
- Integration role: wires this probe into the traced probes build graph; test target uses pbzero and generated decode-side protos.
- Risks: Android-specific proto deps make portability constrained; no visible platform guards here, so higher-level build logic likely decides inclusion.

## `sources/perfetto/src/traced/probes/user_list/user_list_data_source.cc`
- Purpose: reads `/data/system/users/user.list`, parses `type uid` lines, optionally redacts user types not present in a config allowlist, and emits an `AndroidUserList` trace packet.
- Important symbols: static `descriptor` named `android.user_list`; ctor decodes `user_list_config_raw()` into `user_type_filter_`; `Start()`, `Flush()`, `ReadUserListLine()`, `ParseUserListStream()`.
- Dependencies: `ScopedFstream`, `StringSplitter`, `CStringToInt32`, `TraceWriter`, pbzero `AndroidUserList`, filesystem path `/data/system/users/user.list`.
- Integration role: one-shot probe source for Android multi-user metadata, with error reporting via `user_list_packet->set_error(errno_or_parse_code)`.
- Risks: parser returns `-1` although comments mention `EPROTO`; line buffer is fixed at 2048 bytes; every parsed line adds a user entry even when filtered, so filtering is redaction not selection; `Flush()` is a no-op callback because data is flushed in `Start()`.
- Study notes: if `fopen` fails, the packet is still finalized and flushed with an error code. Filtered types are rewritten to literal `android.os.usertype.FILTERED`.

## `sources/perfetto/src/traced/probes/user_list/user_list_data_source.h`
- Purpose: declares the user-list probe and free parsing helpers.
- Important symbols: `User` struct (`type`, `uid`); `ParseUserListStream`; `ReadUserListLine`; `UserListDataSource` with `user_type_filter_` and `writer_`.
- Dependencies: `DataSourceConfig`, Android user list config/trace pbzero headers, `ScopedFstream`, `ProbesDataSource`.
- Integration role: exposes both lifecycle hooks and pure parsing helpers so parsing can be unit-tested without full traced infrastructure.
- Risks: `std::set` is chosen for tiny filter size; good for simplicity, but preserves only membership semantics, not config order.

## `sources/perfetto/src/traced/probes/user_list/user_list_unittest.cc`
- Purpose: exercises individual line parsing and whole-stream parsing, especially filtering/redaction behavior.
- Important symbols: `CreateStreamFromString()` pipe helper; tests for valid lines, incomplete lines, invalid UIDs, unfiltered streams, partial/all/no filter matches.
- Dependencies: `base::Pipe`, `ScopedFstream`, `protozero::HeapBuffered`, generated decode proto `AndroidUserList`.
- Integration role: specifies on-wire behavior: parsing preserves all rows, only `type` is redacted when filter misses.
- Risks surfaced: malformed input aborts parsing on first bad line rather than partially emitting later lines; tests do not cover `Start()` file-open error path.

## `sources/perfetto/src/traced/service/BUILD.gn`
- Purpose: defines the `traced` executable, its shared `service` implementation, the `builtin_producer` component, and unit tests.
- Important configuration: `executable("traced")` is a tiny shell around `libperfetto`; optional zlib compressor dep; Android/tree comments explain binary-size and in-tree behavior; abseil/protobuf-lite assertions constrain dependency closure.
- Dependencies: `libperfetto`, traced extension headers, tracing core/service/ipc, base, config Android zero protos.
- Integration role: separates entrypoint (`main.cc`) from reusable service logic and built-in producer logic used by tests.
- Risks: build behavior is feature-flag heavy (`enable_perfetto_zlib`, `enable_perfetto_re2`, standalone/generator modes), so target contents vary materially by config.

## `sources/perfetto/src/traced/service/builtin_producer.cc`
- Purpose: implements built-in data sources hosted directly inside `traced`, mainly metatrace plus Android sysprop-driven control of lazy daemons and SDK/sysprop guard state.
- Important symbols: datasource/property name constants; `BuiltinProducer::ConnectInProcess`, `OnConnect`, `SetupDataSource`, `StartDataSource`, `StopDataSource`, `MaybeInitiateLazyStop`, `Flush`, `SetAndroidProperty`.
- Dependencies: `TracingService` producer endpoint, `MetatraceWriter`, `TaskRunner`, Android system properties on Android builds, `AndroidSdkSyspropGuardConfig` decoder.
- Integration role: internal producer registered directly with traced service, avoiding IPC for metatrace and acting as a control plane for starting/stopping helper daemons via properties.
- Risks: many behaviors are Android/in-tree only and guarded by build flags; property writes are stateful and partially irreversible (`android_sdk_sysprop_guard_state_` comments say initialized state cannot be undone); delayed stop logic depends on generation counters to avoid property flapping.
- Study notes: `SetupDataSource` handles most lazy/sysprop sources, while `StartDataSource` is effectively only for metatrace writer creation. `StopDataSource` acks metatrace synchronously but not lazy sources.

## `sources/perfetto/src/traced/service/builtin_producer.h`
- Purpose: declares the built-in producer implementation and its internal state machines.
- Important symbols: nested `MetatraceState`, `LazyAndroidDaemonState`, `AndroidSdkSyspropGuardState`; testing seam `virtual bool SetAndroidProperty(...)`; `ConnectInProcess`.
- Dependencies: producer/service core interfaces, `TaskRunner`, `WeakPtrFactory`, `MetatraceWriter`.
- Integration role: state holder for traced-resident producer-side control features.
- Risks: lifetime-sensitive delayed tasks rely on `weak_factory_` being last member; state structs encode subtle semantics like monotonic `generation`.

## `sources/perfetto/src/traced/service/builtin_producer_unittest.cc`
- Purpose: verifies property toggling/refcount behavior for lazy sources and idempotent sysprop-guard initialization.
- Important symbols/config: `MockBuiltinProducer`; `base::TestTaskRunner`; parameterized tests over `should_enable`; repeated `SetupDataSource`/`StopDataSource` loops validate no duplicate property writes.
- Dependencies: Android sysprop guard generated config, gMock sequencing and checkpoints.
- Integration role: codifies intended producer control-plane semantics without needing Android system-property APIs.
- Risks surfaced: stop-delay behavior is tested with `lazy_stop_delay_ms=0`, so tests cover sequencing/generation, not real-time delay robustness.

## `sources/perfetto/src/traced/service/main.cc`
- Purpose: trivial executable shim delegating to `perfetto::ServiceMain`.
- Important symbols: `main`, `ServiceMain`.
- Dependencies: `perfetto/ext/traced/traced.h`.
- Integration role: keeps the binary entrypoint tiny so most implementation lives in reusable library code.
- Risks: none visible beyond standard process entrypoint delegation.

## `sources/perfetto/src/traced/service/service.cc`
- Purpose: command-line/service bootstrap for `traced`: parses options, initializes tracing service IPC host, binds sockets, optionally adjusts permissions, starts builtin producer/watchdog, and runs the task loop.
- Important symbols/config: `PrintUsage`; `ServiceMain`; long options `--background`, `--version`, `--set-socket-permissions`, `--enable-relay-endpoint`; `TracingService::InitOpts`; `TRACED_NOTIFY_FD`; Android extension-descriptor loading and `sys.trace.traced_started`.
- Dependencies: IPC host/service, default socket helpers, watchdog, daemonization, file permissions, Android props, zlib compressor when enabled, `BuiltinProducer` in Android-tree builds.
- Integration role: main orchestration layer between environment/build flags and actual service runtime.
- Risks: multiple environment-dependent paths (`ANDROID_SOCKET_*`, `traced.relay_producer_port`, notify FDs) change startup behavior significantly; socket permission parsing is strict via `PERFETTO_CHECK`; removal/rebinding of named sockets can have external coordination implications.
- Study notes: relay endpoint can be forced either by flag or Android property. Builtin producer is only instantiated under `PERFETTO_ANDROID_BUILD`.

## `sources/perfetto/src/traced_relay/BUILD.gn`
- Purpose: builds the `traced_relay` executable, its shared library sources, unit tests, and optional integration tests.
- Important configuration: `executable("traced_relay")` around `relay_service_main.cc`; `source_set("lib")` includes relay service and socket relay handler; integration tests gated by `enable_perfetto_integration_tests`.
- Dependencies: traced extension headers, IPC protos/wire protocol, base/socket utilities, relay IPC client support.
- Integration role: isolates relay-specific runtime and tests from main `traced`.
- Risks: relay feature depends on IPC/producer relay components and platform socket support; integration tests are opt-in.

## `sources/perfetto/src/traced_relay/relay_service.cc`
- Purpose: implements both the global `RelayClient` used for host connection/time sync and `RelayService`, which accepts local producer connections and forwards them to remote traced instances.
- Important symbols: `GenerateSetPeerIdentityRequest`; `SetSystemInfo`; `RelayClient::{Connect,OnConnect,OnServiceConnected,SendSyncClockRequest,OnSyncClockResponse}`; `RelayService::{Start,OnNewIncomingConnection,OnConnect,ReconnectRelayClient,GetMachineIdHint}`; `RelayServiceMain`.
- Dependencies: `UnixSocket`, `RelayIPCClient`, buffered IPC frame serialization, clock snapshot capture, system-info helpers, default socket env/config, watchdog, platform-specific `statx`/`uname`/QNX APIs.
- Integration role: enables multi-machine tracing by proxying producer traffic and maintaining separate relay control traffic for machine identity and remote clock synchronization.
- Risks: connection lifecycle is complex and split across two abstractions; pending connections buffer a forged `SetPeerIdentity` frame before remote connect succeeds; pseudo boot ID generation is platform-specific and may legitimately return empty; retry backoff is stateful and depends on whether IPC ever connected.
- Study notes: `RelayClient` runs a PING then UPDATE sync-clock cycle and reschedules every 30s. `RelayServiceMain` requires `GetRelaySocket()` to be non-empty and can bind via Android init-provided socket FD.

## `sources/perfetto/src/traced_relay/relay_service.h`
- Purpose: declares relay-side control/client classes and public testing hooks.
- Important symbols: `RelayClient` with `Phase { CONNECTING, PING, UPDATE }`; `RelayService::PendingConnection`; `GetMachineIdHint`; testing setters for disabling relay client or overriding machine ID hint.
- Dependencies: `UnixSocket`, tracing service forward decls, `SocketRelayHandler`, `RelayIPCClient`.
- Integration role: clean split between control-plane relay connection (`RelayClient`) and data-plane socket forwarding (`SocketRelayHandler` managed by `RelayService`).
- Risks: header exposes several testing-only knobs, which signal internal complexity around timing and identity generation.

## `sources/perfetto/src/traced_relay/relay_service_integrationtest.cc`
- Purpose: end-to-end validation of relayed producer traffic, multi-relay machine ID assignment, and relay-client clock sync/system-info emission.
- Important scenarios: `BasicCase`, `MachineID_MultiRelayService`, `RelayClient`; uses `TestHelper`, `FakeProducerThread`, `TraceConfig::set_trace_all_machines(true)`.
- Dependencies: daemon-starting test harness, generated trace/test config protos, remote clock sync proto.
- Integration role: proves actual traced/traced_relay interoperability instead of just unit behavior.
- Risks surfaced: machine ID ordering across multiple relay services is nondeterministic; tests rely on available local TCP ports and event-loop checkpoints.

## `sources/perfetto/src/traced_relay/relay_service_main.cc`
- Purpose: trivial executable shim delegating to `perfetto::RelayServiceMain`.
- Important symbols: `main`, `RelayServiceMain`.
- Dependencies: `perfetto/ext/traced/traced.h`.
- Integration role: keeps relay binary entrypoint separate from implementation.
- Risks: none visible.

## `sources/perfetto/src/traced_relay/relay_service_unittest.cc`
- Purpose: unit-tests relay service socket pairing, injected `SetPeerIdentity`, machine-ID hint stability, and relay-client error handling.
- Important symbols: `TestEventListener`; tests `SetPeerIdentity`, `MachineIDHint`, `OnErrorCallback`, relay-client standalone identity send.
- Dependencies: `UnixSocket`, IPC frame deserializer, `TestTaskRunner`, gMock.
- Integration role: verifies pre-queued identity injection before producer payload, and exercises reconnect/error paths without full traced service.
- Risks surfaced: tests are disabled on macOS/Windows because abstract sockets/pseudo boot ID support differ; pseudo boot ID expectations are platform-conditional even within supported OSes.

## `sources/perfetto/src/traced_relay/socket_relay_handler.cc`
- Purpose: implements low-level bidirectional socket forwarding on a dedicated I/O thread using `poll(2)` and per-socket buffers.
- Important symbols: `FdPoller::{Poll,Notify,WatchFd,UnwatchFd,RemoveWatch}`; `SocketRelayHandler::{AddSocketPair,Run,OnFdReadable,OnFdWritable,GetSocketPair,RemoveSocketPair}`.
- Dependencies: `poll`, `EventFd`, `UnixSocketRaw`, `Watchdog`, thread/mutex utilities.
- Integration role: data-plane engine for relaying arbitrary producer IPC bytes once `RelayService` has paired local and remote sockets.
- Risks: POLLHUP/POLLERR are only logged/ignored at poller level and actual closure is inferred from read/write failures; TODO notes remaining buffered data is dropped on disconnect; backpressure handling disables `POLLIN` when buffers fill, so correctness depends on re-enabling writes/reads carefully.
- Study notes: work is marshaled onto the I/O thread via `RunOnIOThread()` and `EventFd` wakeups; `SocketRelayHandler` owns socket lifetime through `SocketPair`.

## `sources/perfetto/src/traced_relay/socket_relay_handler.h`
- Purpose: declares the polling utility, buffered socket wrapper, and relay handler.
- Important symbols: `FdPoller::Watcher`; `SocketWithBuffer` with fixed `kBuffSize = ipc::kIPCBufferSize`; `SocketPair`; `SocketRelayHandler` with I/O thread, `pending_tasks_`, `socket_pairs_by_fd_`.
- Dependencies: `poll.h`, `EventFd`, `FlatHashMap`, `UnixSocketRaw`, IPC basic types.
- Integration role: infrastructure layer beneath `RelayService`, not specific to Perfetto protocol framing.
- Risks: `SocketWithBuffer::DequeueData()` uses `memmove`, so heavy traffic may incur copying; `RunOnIOThread` queues `packaged_task<void()>`, so shutdown/ordering correctness matters.

## `sources/perfetto/src/traced_relay/socket_relay_handler_unittest.cc`
- Purpose: stress-tests buffering and bidirectional relay correctness with randomized payloads and varying connection counts.
- Important symbols: `SocketRelayHandlerTest`; `SetUpEndToEndSockets`; `SocketWithBufferTest`; parameterized connection counts.
- Dependencies: real `UnixSocketRaw` pairs, thread pool, random generators, sanitizer-conditioned test scaling.
- Integration role: validates the relay loop under concurrent request/response patterns rather than protocol-specific messages.
- Risks surfaced: test uses blocking reads/writes around a nonblocking relay core, so it mainly validates end-to-end delivery, not fairness or latency.

## `sources/perfetto/src/tracing/BUILD.gn`
- Purpose: top-level build graph for Perfetto client tracing API, backends, integration tests, benchmarks, and shared/common components.
- Important configuration: `group("client_api")` chooses real or fake system backend depending on `enable_perfetto_ipc`; `client_api_without_backends` explicitly `assert_no_deps = [ "service" ]`; `in_process_backend`, `system_backend`, `benchmarks`.
- Dependencies: public tracing headers, config/trace protos, base, tracing core/service/ipc.
- Integration role: enforces architectural layering between API surface, backend implementations, and service-side code.
- Risks: feature flags materially change dependency graph and dead-code-elimination assumptions; `client_api_no_backends_compile_test` exists specifically to catch layering leaks.

## `sources/perfetto/src/tracing/api_benchmark.cc`
- Purpose: Google Benchmark suite for tracing API overhead in disabled/enabled cases for custom data sources and track events.
- Important symbols: `BenchmarkDataSource`; `StartTracing`; benchmarks `BM_TracingDataSourceDisabled`, `BM_TracingDataSourceLambda`, `BM_TracingDataSourceLambdaDifferentPacketSize`, `BM_TracingTrackEvent*`; helper `GetForTestingPacketSizeFromTrace`.
- Dependencies: in-process backend initialization, track event registration, trace/test protos, Google Benchmark.
- Integration role: measures API/runtime costs and packet-size sensitivity while using actual tracing session setup.
- Risks: `Tracing::Initialize` and registration happen in helper calls, so benchmark isolation depends on Perfetto’s internal idempotence; packet-size benchmark stops and reads trace each run, mixing write cost with teardown/read cost.

## `sources/perfetto/src/tracing/console_interceptor.cc`
- Purpose: interceptor that decodes track events into human-readable console output with optional ANSI coloring, timestamps, track labels, and debug annotations.
- Important symbols: color helpers (`ConsoleColor`, `kTurboColors`, `HueToRGB`, `CounterToHue`); `ConsoleInterceptor::Delegate`; `Register`, `OnSetup`, `OnStart`, `OnTracePacket`, `Printf`, `Flush`, `PrintDebugAnnotations`, `PrintDebugAnnotationValue`.
- Dependencies: interceptor framework, `TrackEventStateTracker`, console config generated protos, file I/O, ANSI-capable terminals.
- Integration role: alternate sink for tracing sessions, transforming pbzero packets into live textual diagnostics rather than buffered trace storage.
- Risks: output formatting is stateful and thread-local; buffer overflow path flushes and then prints directly to a `FILE*`; testing hook `g_output_fd_for_testing` is global; recursive debug annotation printing can expand arbitrarily nested data.
- Study notes: colors depend on TTY unless overridden by config. Track labels come from name, `pid:tid`, pid-only, or UUID fallback.

## `sources/perfetto/src/tracing/core/BUILD.gn`
- Purpose: builds platform-independent tracing core, its unit tests, and test-support trace writer utilities.
- Important configuration: `source_set("core")` includes shared memory ABI, arbiter, trace packet/writer internals; tests cover ID allocator, patch list, null writer, shared memory ABI, trace packet/writer.
- Dependencies: public ext tracing core headers, protozero, base, zero-copy trace protos.
- Integration role: foundational library beneath both client API and service paths.
- Risks: some tests excluded on Windows because `test_task_runner` is unavailable, so cross-platform coverage differs.

## `sources/perfetto/src/tracing/core/id_allocator.cc`
- Purpose: implements a fixed-pool unsigned ID allocator with wraparound search and explicit free.
- Important symbols: `IdAllocatorGeneric::{AllocateGeneric,FreeGeneric,IsEmpty}`; members `max_id_`, `last_id_`, `ids_`.
- Dependencies: only basic STL and Perfetto logging checks.
- Integration role: reusable low-level allocator for writer/chunk/session-like numeric IDs.
- Risks: uses `std::vector<bool>` bitset specialization; `FreeGeneric` logs fatal on invalid frees but returns, so behavior depends on build/assert mode; allocation is O(max_id) worst case.

## `sources/perfetto/src/tracing/core/id_allocator.h`
- Purpose: typed wrapper over the generic allocator.
- Important symbols: template `IdAllocator<T>`; `Allocate`, `AllocateMultiple`, `Free`; compile-time constraints require unsigned integral `T` no larger than `uint32_t`.
- Dependencies: STL type traits/vector, `IdAllocatorGeneric`.
- Integration role: gives call sites narrower ID types without templating the heavy generic implementation.
- Risks: `AllocateMultiple` partially allocates then rolls back on exhaustion, so callers should expect all-or-nothing behavior only.

## `sources/perfetto/src/tracing/core/id_allocator_unittest.cc`
- Purpose: validates uniqueness, exhaustion, wraparound reuse, boundary IDs, `uint8_t` corner cases, and multi-allocation rollback semantics.
- Important symbols: custom matcher `ElementsAreUnique`; tests `IdAllocation`, `IdAllocation_U8`, `IdAllocationMultiple`.
- Dependencies: gTest/gMock, STL sets/unordered sets.
- Integration role: documents allocator contract, especially reuse of freed IDs and failure returning zero/empty container.
- Risks surfaced: none beyond intended fatal-on-invalid-use not being directly exercised.

## `sources/perfetto/src/tracing/core/in_process_shared_memory.cc`
- Purpose: minimal implementation of `InProcessSharedMemory` accessors and destructor definitions.
- Important symbols: `InProcessSharedMemory::~InProcessSharedMemory`, `Factory::~Factory`, `start()`, `size()`.
- Dependencies: backing `PagedMemory`.
- Integration role: concrete intra-process `SharedMemory` implementation for the in-process backend/service path.
- Risks: none visible here; most behavior lives inline/in header.

## `sources/perfetto/src/tracing/core/in_process_shared_memory.h`
- Purpose: declares a `SharedMemory` implementation backed by process-local paged memory.
- Important symbols: constants `kDefaultSize`, `kShmemEmulationSize`; ctor allocating `base::PagedMemory`; static `Create`; nested `Factory`.
- Dependencies: `PagedMemory`, public `SharedMemory` interface.
- Integration role: supplies memory transport for producer/service communication when both live in one process.
- Risks: despite name, it is not OS-shared memory; callers needing cross-process sharing must use another implementation.

## `sources/perfetto/src/tracing/core/null_trace_writer.cc`
- Purpose: no-op `TraceWriter` implementation that accepts trace-packet API usage without producing output.
- Important symbols: ctor initializes null scattered stream and pre-finalized root packet; `NewTracePacket`, `FinishTracePacket`, `Flush`, `writer_id`, `written`, `drop_count`.
- Dependencies: protozero scattered null delegate/stream, `TracePacket` pbzero.
- Integration role: sink for tests or disabled/placeholder paths that still need syntactically valid writer interactions.
- Risks: caller must finalize/take-finish packets correctly; `Flush()` checks no packet is open.

## `sources/perfetto/src/tracing/core/null_trace_writer.h`
- Purpose: declares the null writer.
- Important symbols: members `delegate_`, `stream_`, `cur_packet_`; overrides for trace writer interface.
- Dependencies: ext tracing `TraceWriter`, protozero root/scattered writer classes.
- Integration role: provides a cheap writer object compatible with normal packet-building code.
- Risks: owns a single reusable packet object; misuse of `TakeStreamWriter()` without `FinishTracePacket()` breaks invariants.

## `sources/perfetto/src/tracing/core/null_trace_writer_unittest.cc`
- Purpose: verifies API contract for `NullTraceWriter`, including packet creation, explicit finish after taking the stream writer, and flush callback behavior.
- Important symbols: death test `NewTracePacketTakeStreamWriterNoFinish`; stress loops over many packets.
- Dependencies: protozero stream writer, test utils.
- Integration role: preserves writer lifecycle expectations even for the null implementation.
- Risks surfaced: unfinalized previous packet is a hard DCHECK violation.

## `sources/perfetto/src/tracing/core/patch_list.h`
- Purpose: stable-address container for deferred proto size-field patches when nested messages span shared-memory chunks.
- Important symbols: `Patch` (`chunk_id`, `offset`, `size_field`, `is_patched()`); `PatchList` using `std::forward_list` plus `last_` iterator to emulate push-back.
- Dependencies: shared-memory ABI constants/types, logging.
- Integration role: supports out-of-band patch metadata needed by chunked trace packet serialization.
- Risks: pointer stability is the core requirement, which is why vector-like containers are avoided; comments note move-constructor concerns elsewhere in the codebase.

## `sources/perfetto/src/tracing/core/patch_list_unittest.cc`
- Purpose: validates insertion/removal semantics and pointer stability of `PatchList`.
- Important symbols: stream printer for `Patch`; tests `InsertAndRemove`, `PointerStability`.
- Dependencies: gTest/gMock.
- Integration role: guards the specific container guarantees relied on by proto patch backfilling.
- Risks surfaced: none beyond structural assumptions being explicit.

## `sources/perfetto/src/tracing/core/shared_memory_abi.cc`
- Purpose: core implementation of Perfetto’s shared-memory buffer ABI: page partitioning, chunk state transitions, header layout, and concurrency-safe acquire/release logic.
- Important symbols: retry logic `kRetryAttempts`; helpers `WaitBeforeNextAttempt`, `InitChunkSizes`, `ClearChunkHeader`; `SharedMemoryABI::{Initialize,TryPartitionPage,TryAcquireChunk,GetFreeChunks,ReleaseChunk,GetPageAndChunkIndex}`; nested `Chunk` move semantics.
- Dependencies: atomics, platform build config, timing/sleep helpers, public `shared_memory_abi.h`.
- Integration role: fundamental ABI contract between trace writers/producers and tracing service readers for chunk ownership and packet accounting.
- Risks: heavy reliance on exact atomic/object layout and static assertions; some invalid states still use `PERFETTO_CHECK/DFATAL` instead of graceful error handling; contention fallback after repeated CAS failure leaves page potentially stuck.
- Study notes: two modes exist, default and shmem emulation, with different legal chunk-state transitions. Freeing the last chunk in a page de-partitions the page by resetting header bitmap to zero.

## `sources/perfetto/src/tracing/core/shared_memory_abi_unittest.cc`
- Purpose: exhaustive state-machine tests for page partitioning, chunk acquisition/release, header propagation, flag manipulation, and shmem-emulation behavior across multiple page sizes.
- Important symbols: parameterized `SharedMemoryABITest`; tests `NominalCases` and `ShmemEmulation`.
- Dependencies: aligned test buffer harness, public shared memory ABI types.
- Integration role: executable specification for chunk/page lifecycle invariants and layout math.
- Risks surfaced: tests reflect strong assumptions about page layouts and chunk counts; any ABI bitfield changes would require broad updates.
