## `sources/perfetto/src/ipc/deferred_unittest.cc`
Purpose: unit-tests `perfetto::ipc::Deferred<T>` / `AsyncResult<T>` lifecycle semantics. It validates bind/resolve/reject behavior, RAII auto-reject on destruction, move safety, rebinding, streaming replies via `has_more`, and specialization-to-`DeferredBase` conversion.

Important symbols: `EXPECT_DCHECK` gates death-testing on `PERFETTO_DCHECK_IS_ON()`, `TestMessage` comes from generated proto, and tests exercise `fd`, `success()`, pointer-like access, and `has_more()`. Integration role: this is the contract document for async IPC reply handling used by host/service proxy code. Risks/study notes: semantics are intentionally strict around double resolve/reject and moved-from reuse; streaming depends on final `has_more=false` or scope exit to terminate the callback chain.

## `sources/perfetto/src/ipc/host_impl.cc`
Purpose: concrete IPC host/server implementation handling socket accept, frame parsing, service exposure, method dispatch, peer identity propagation, and reply emission. It is the central server-side runtime behind `Host::CreateInstance`.

Important symbols/configuration: `kHostSockFamily` chooses TCP vs Unix based on `kUseTCPSocket`; `GenerateMachineID` hashes remote host identity for non-local clients; `ClientConnection` exposes `GetPosixPeerUid()` / `GetLinuxPeerPid()`. `OnReceivedFrame` dispatches `BindService`, `InvokeMethod`, and `SetPeerIdentity`; `OnInvokeMethod` decodes request protobufs via `ServiceDescriptor`, binds a `Deferred<ProtoMessage>` unless `drop_reply`, sets `service->client_info_` and `received_fd_`, then invokes the service method. `ReplyToMethodInvocation` serializes replies into wire `Frame`s, preserving `has_more` and optional FD transfer.

Dependencies: `base::UnixSocket`, `TaskRunner`, crash keys, `Service`, `ServiceDescriptor`, `BufferedFrameDeserializer`, generated `wire_protocol.gen.h`. Integration role: glue between transport framing and service descriptor-driven dispatch. Risks/study notes: request decoding failures silently return unsuccessful replies; peer identity overrides are trusted for non-Unix sockets once `SetPeerIdentity` arrives; send timeout shutdown semantics are relied on to avoid hangs; `received_fd_` is single-slot and DCHECKed, so concurrent/malformed extra FDs are not tolerated.

## `sources/perfetto/src/ipc/host_impl.h`
Purpose: declares `HostImpl` and its nested per-client/per-service state. This is the structural definition for the implementation in `host_impl.cc`.

Important symbols: `kDefaultIpcTxTimeoutMs`, `ClientConnection` with buffered deserializer, received FD, Fuchsia send callback, UID/PID overrides, machine identity fields; `ExposedService` binds `ServiceID`, name, and owned `Service`. Integration role: exposes the event-listener hooks required by `base::UnixSocket::EventListener` and keeps socket/client/service maps. Risks/study notes: thread-affinity is enforced via `PERFETTO_THREAD_CHECKER`; `Initialize` is declared but not visible/used here, so current construction path is constructor-based.

## `sources/perfetto/src/ipc/host_impl_unittest.cc`
Purpose: server-side unit/integration tests for `HostImpl` behavior across bind/invoke/reply/disconnect/FD/identity flows. It builds a fake service and fake client on real or test sockets.

Important symbols: `FakeService` exposes one descriptor-defined method with a mock `OnFakeMethod1`; `FakeClient` serializes/receives raw `Frame`s and tracks request IDs; `HostImplTest` provisions either normal socket-based or Fuchsia adopted-socket setup. Coverage includes failed/successful bind, nonexistent method rejection, normal reply, `drop_reply`, FD send/receive, disconnect-before-reply, async moved `DeferredBase`, and `ClientInfo`/`SetPeerIdentity` on Unix vs TCP.

Dependencies: `TestTaskRunner`, `TestSocket`, generated test protos, GMock, `BufferedFrameDeserializer`. Integration role: regression net for host transport and service-dispatch contract. Risks/study notes: tests assume reply correlation via monotonically increasing request IDs and one terminal reply unless `has_more`; there are TODO gaps for many-clients/out-of-order/streaming/leak scenarios.

## `sources/perfetto/src/ipc/protoc_plugin/BUILD.gn`
Purpose: GN target for the custom protobuf IPC code generator executable `ipc_plugin`. It builds a host-side tool, not a runtime library.

Important configuration: `perfetto_host_executable("ipc_plugin")` with source `ipc_plugin.cc`; depends on shared host defaults, protobuf compiler library support, and `src/base`. Integration role: part of build-time stub generation for `.proto` service definitions. Risk/study note: runtime IPC code relies on generated outputs from this tool, so build availability matters.

## `sources/perfetto/src/ipc/protoc_plugin/ipc_plugin.cc`
Purpose: custom `protoc` plugin that emits Perfetto IPC service and proxy C++ wrappers from protobuf `service` definitions. It generates both `.ipc.h` and `.ipc.cc`.

Important symbols/configuration: string templates like `kHeaderSvcClass`, `kHeaderProxyClass`, `kCppMethodDescriptor`, `kCppMethod`; `IPCGenerator::Generate` parses the only supported option `wrapper_namespace=...`, rejects `cc_generic_services`, emits include guards, includes `.gen.h` for the main and imported protos, and writes descriptor/forwarder code. `ForEachMethod` extracts unqualified input/output type names, and generated proxy methods call `BeginInvoke`.

Dependencies: protobuf compiler APIs, `perfetto/ext/base/string_utils.h`, runtime headers `deferred.h`, `service.h`, `service_proxy.h`, `codegen_helpers.h`. Integration role: establishes descriptor metadata and client/server method signatures used by `HostImpl` and `ServiceProxy`. Risks/study notes: comment explicitly notes cross-namespace message types are not fully qualified, so imported types in different namespaces are a known weakness; `wrapper_namespace_` is mutable state on the generator object, so repeated invocations assume per-process single generate flow.

## `sources/perfetto/src/ipc/service_proxy.cc`
Purpose: client-side proxy base implementation for bound IPC services. It tracks remote method IDs, starts invokes through `ClientImpl`, and resolves deferred callbacks when replies arrive.

Important symbols: `InitializeBinding`, `BeginInvoke`, `EndInvoke`, `OnConnect`, `OnDisconnect`, `GetWeakPtr`. `BeginInvoke` computes `drop_reply` from `DeferredBase::IsBound()`, calls `ClientImpl::BeginInvoke`, and stores callbacks in `pending_callbacks_` by `RequestID`; `EndInvoke` resolves an `AsyncResult<ProtoMessage>` and erases terminal callbacks unless `has_more`.

Dependencies: `client_impl.h`, `ServiceDescriptor`, `WeakPtr`, wire protocol types. Integration role: generated proxies subclass this and expose typed methods; `HostImpl` replies flow back here. Risks/study notes: unexpected replies trigger `PERFETTO_DFATAL`; disconnect clears pending callbacks, relying on `DeferredBase` destruction to reject them; destructor unbinds only if still connected and client exists.

## `sources/perfetto/src/ipc/test/client_unittest_messages.proto`
Purpose: minimal proto schema for host/client unit tests. It defines request/reply payloads used by fake services.

Important schema: `RequestProto.data = 1`, `ReplyProto.data = 2`, with reply field number deliberately different to ensure tests do not accidentally depend on matching field IDs. Integration role: generates message classes for host/service invocation tests. Study note: `syntax = "proto2"` means field presence semantics are available.

## `sources/perfetto/src/ipc/test/deferred_unittest_messages.proto`
Purpose: simple proto backing deferred async-result tests. It only models an integer/string payload.

Important schema: `TestMessage.num = 1`, `TestMessage.str = 2`. Integration role: used to verify typed `AsyncResult<TestMessage>` accessors plus auxiliary FD metadata carried outside protobuf. Study note: the FD is not in the proto; tests show it is transport-side metadata on `AsyncResult`.

## `sources/perfetto/src/ipc/test/greeter_service.proto`
Purpose: end-to-end IPC service definition for codegen and integration testing. It intentionally uses package `ipc_test`, not `perfetto.*`, to flush namespace bugs in generated headers.

Important schema: `service Greeter` with `SayHello` and `WaveGoodbye`, both request/replying with `GreeterRequestMsg` / `GreeterReplyMsg`. Integration role: feeds the custom protoc plugin and generated stub/proxy used in `ipc_integrationtest.cc`. Risk/study note: because generator uses unqualified type names internally, this file is directly relevant to namespace correctness.

## `sources/perfetto/src/ipc/test/ipc_integrationtest.cc`
Purpose: full-stack IPC integration test from `Host` to generated `GreeterProxy` over real sockets or Fuchsia socket pairs. It validates generated stub/proxy interoperability, not just raw frame transport.

Important symbols: `MockGreeterService` derives from generated `::ipc_test::gen::Greeter`; `MockEventListener` checks proxy connect/disconnect; client binds service via `Client::BindService(svc_proxy->GetWeakPtr())`. Test exercises typed deferred replies for `SayHello` and `WaveGoodbye`.

Dependencies: `Client`, `Host`, `TestTaskRunner`, generated `.gen.h` and `.ipc.h`, GMock. Integration role: sanity-checks the entire codegen + runtime stack. Risks/study notes: only happy-path RPCs are covered here; no streaming or FD transfer coverage in this end-to-end layer.

## `sources/perfetto/src/ipc/test/test_socket.h`
Purpose: tiny cross-platform helper for naming/destroying test sockets. It avoids a separate `.cc` via inline definitions.

Important symbols/configuration: `TestSocket::name()`, `family()`, `Destroy()` vary by platform: Windows uses deterministic localhost TCP ports, Android uses abstract Unix sockets (`@name`), Fuchsia uses placeholder `"zx_socket"`, other Unix uses `/tmp/<test>.sock`. Integration role: normalizes socket setup across IPC tests. Risk/study note: Windows naming hashes test name into a port range, so collisions are possible in theory but bounded.

## `sources/perfetto/src/ipc/virtual_destructors.cc`
Purpose: provides out-of-line virtual destructor definitions for pure virtual IPC interfaces to satisfy `-Wweak-vtables`. It centralizes otherwise trivial one-line translation units.

Important symbols: destructors for `Client`, `Host`, `Service`, and `ServiceProxy::EventListener`. Integration role: linker/ABI support for interface types used across the IPC subsystem. Study note: this file is purely binary/ODR hygiene.

## `sources/perfetto/src/java_sdk/main/AndroidManifest.xml`
Purpose: manifest for the sample Android app packaging the Java SDK demo. It declares the app package and launcher activity.

Important configuration: package `com.google.perfetto.sdk`, `minSdkVersion="31"`, `MainActivity` exported with `MAIN`/`LAUNCHER` intent filter. Integration role: runnable sample app target referenced by instrumentation tests. Risk/study note: exported activity is intentional for launcher visibility.

## `sources/perfetto/src/java_sdk/main/BUILD.gn`
Purpose: GN build entry for the Java SDK sample library and app. It is gated behind `enable_perfetto_android_java_sdk`.

Important configuration: `perfetto_android_library("perfetto_lib")` packages `PerfettoExampleWrapper.java` and depends on JNI target `cpp:perfetto_example_jni_lib`; `perfetto_android_app("perfetto_java_sdk_app")` builds `MainActivity.java` plus resources and depends on `:perfetto_lib`. Integration role: wires Java/JNI sample artifacts into Android builds. Risk/study note: library and app manifests are separate, which matters for test packaging and manifest merging.

## `sources/perfetto/src/java_sdk/main/LibraryAndroidManifest.xml`
Purpose: minimal manifest for the reusable Android library artifact. It carries package identity and min SDK only.

Important configuration: same package `com.google.perfetto.sdk`, `minSdkVersion="31"`. Integration role: merged into consumers of `perfetto_lib`. Study note: no application/component declarations, so runtime entrypoints come from the app manifest.

## `sources/perfetto/src/java_sdk/main/cpp/BUILD.gn`
Purpose: GN target for the JNI bridge library used by the Java SDK sample. It compiles the native wrapper and tracing example against `libperfetto_c`.

Important configuration: `perfetto_android_jni_library("perfetto_example_jni_lib")`, binary name `libperfetto_jni_wrapper_lib.so`, `bazel_linkopts = "-llog"`, and deps on shared defaults plus `src/shared_lib:libperfetto_c`. Integration role: produces the `.so` loaded from Java. Risk/study note: binary name must match `System.loadLibrary("perfetto_jni_wrapper_lib")`.

## `sources/perfetto/src/java_sdk/main/cpp/com_google_perfetto_sdk_PerfettoExampleWrapper.cc`
Purpose: JNI registration/bridge layer exposing native functions to `PerfettoExampleWrapper.java`. It adapts Java strings to C++ and calls `run_main`.

Important symbols: `Java_com_google_perfetto_sdk_PerfettoExampleWrapper_runPerfettoMain`, `...incrementIntCritical`, static `JNINativeMethod myMethods[]`, and `JNI_OnLoad` with `FindClass`/`RegisterNatives`. Dependencies: JNI and `example.h`. Integration role: explicit native registration rather than relying on name-based discovery alone. Risks/study notes: `GetStringUTFChars` return value is not null-checked; `incrementIntCritical` is registered as a normal native despite Java using `@CriticalNative`, so correctness depends on compatible registration/signature conventions.

## `sources/perfetto/src/java_sdk/main/cpp/com_google_perfetto_sdk_PerfettoExampleWrapper.h`
Purpose: small JNI header declaring `JNI_OnLoad` with C linkage guards. It exists mainly for explicit symbol declaration.

Important symbols: `JNIEXPORT jint JNI_OnLoad(JavaVM* vm, void*);`. Integration role: included by the JNI implementation target. Study note: no per-method declarations because registration is manual.

## `sources/perfetto/src/java_sdk/main/cpp/example.cc`
Purpose: native sample workload showing in-process Perfetto tracing using the C public API. It initializes track-event tracing, emits a few rendering events, stops tracing, and writes the trace file.

Important symbols/configuration: `EXAMPLE_CATEGORIES`, `PERFETTO_TE_CATEGORIES_DEFINE`, `InitializePerfetto`, `StartTracing`, `StopTracing`, `DrawPlayer`, `DrawGame`, and `run_main`. `TracingSession::Builder` enables `track_event` and category `"*"`, then events are emitted with `PERFETTO_TE_*` macros.

Dependencies: `utils.h`, `perfetto/public/producer.h`, track-event macros, C++ I/O/thread/chrono. Integration role: backing implementation for the Java sample and instrumentation test. Risks/study notes: output writing does not check open/write failures; sleeps make the sample slowish by design; stdout `printf` guidance mentions `example.pftrace` even though the output path is caller-provided.

## `sources/perfetto/src/java_sdk/main/cpp/example.h`
Purpose: public declaration for the native sample entrypoint used by JNI. It keeps the JNI wrapper decoupled from implementation details.

Important symbol: `int run_main(const std::string& output_file_path);`. Integration role: single-function bridge contract. Study note: no namespace wrapping, so it is a plain global helper for the sample.

## `sources/perfetto/src/java_sdk/main/cpp/utils.cc`
Purpose: helper implementation for building and controlling `libperfetto_c` tracing sessions from C++. It serializes trace config protobufs through the C ABI and wraps asynchronous stop/flush APIs.

Important symbols: `TracingSession::Builder::Build`, `TracingSession::Adopt`, move constructor, destructor, `FlushBlocking`, `WaitForStopped`, `StopAsync`, `StopBlocking`, `ReadBlocking`. `Build()` constructs `perfetto_protos_TraceConfig` with one buffer and one datasource, optionally embedding `TrackEventConfig` enabled/disabled categories, then creates an in-process tracing session and starts it.

Dependencies: Perfetto public ABI headers (`heap_buffer.h`, `tracing_session_abi.h`, generated `.pzc.h` config schemas), plus `utils.h`. Integration role: reusable native support layer for the Java SDK sample. Risks/study notes: `FlushBlocking` captures `result` by reference from an async callback and assumes callback always fires before return; destructor force-stops active sessions, so ownership semantics are RAII-heavy.

## `sources/perfetto/src/java_sdk/main/cpp/utils.h`
Purpose: declarations for a simple synchronization primitive and RAII tracing-session wrapper around the C ABI. It is copied from shared-lib test utilities.

Important symbols: `WaitableEvent` with `Notify`, `WaitForNotification`, `IsNotified`; `TracingSession` and nested fluent `Builder`. Integration role: higher-level control plane used by `example.cc`. Risks/study notes: `TracingSession` is move-only and internally owns a raw `PerfettoTracingSessionImpl*`; there is no copy protection shown beyond lack of copy ctors, so callers must respect move semantics.

## `sources/perfetto/src/java_sdk/main/java/com/google/perfetto/sdk/MainActivity.java`
Purpose: sample Android activity invoking the JNI-backed Perfetto trace capture and surfacing a basic result message. It acts as the app’s runtime smoke test.

Important symbols: `onCreate`, `PerfettoExampleWrapper.doRunPerfettoMain`, output file `from_java_example.pftrace`, and UI text update via `R.id.sample_text`. Dependencies: Android `Activity`, `Formatter`, `Log`, `TextView`, Java `File`. Integration role: exercises app->Java wrapper->JNI->native tracing end to end. Risks/study notes: work runs on the UI thread, including native trace creation and file I/O, which is acceptable for a sample but poor for production UX.

## `sources/perfetto/src/java_sdk/main/java/com/google/perfetto/sdk/PerfettoExampleWrapper.java`
Purpose: Java façade around the JNI library. It centralizes library loading and exposes the sample native methods.

Important symbols: static `System.loadLibrary("perfetto_jni_wrapper_lib")`, `doRunPerfettoMain`, private native `runPerfettoMain`, and `@CriticalNative public static native int incrementIntCritical(int value)`. Integration role: only Java entrypoint used by app and tests. Risks/study notes: `doRunPerfettoMain` instantiates a wrapper object only to invoke an instance native; `@CriticalNative` has ABI/runtime constraints and should stay in sync with the C registration path.

## `sources/perfetto/src/java_sdk/main/res/layout/activity_main.xml`
Purpose: minimal sample app layout. It only contains a root `LinearLayout` and a `TextView`.

Important configuration: `@+id/sample_text` is the only UI element updated by `MainActivity`; root has full-screen dimensions. Integration role: trivial presentation for the sample result. Study note: unused `app`/`tools` namespaces suggest template-derived XML.

## `sources/perfetto/src/java_sdk/test/AndroidSelfInstrumentTestManifest.xml`
Purpose: manifest used for self-instrument test packaging metadata in one build path. It points instrumentation at the test package itself.

Important configuration: package `com.google.perfetto.sdk.test`, `AndroidJUnitRunner`, `targetPackage="com.google.perfetto.sdk.test"`, `minSdkVersion="31"`. Integration role: referenced as `android_bp_test_manifest` by the instrumentation target. Study note: this differs intentionally from the normal test manifest below.

## `sources/perfetto/src/java_sdk/test/AndroidTestManifest.xml`
Purpose: instrumentation manifest for the test APK that targets the sample app package. It defines how Android runs the test app against the main app.

Important configuration: package `com.google.perfetto.sdk.test`, runner `AndroidJUnitRunner`, `targetPackage="com.google.perfetto.sdk"`, `minSdkVersion="31"`. Integration role: manifest for `perfetto_java_sdk_test_app`. Study note: the distinction between target package here and self-instrument manifest above is easy to miss.

## `sources/perfetto/src/java_sdk/test/BUILD.gn`
Purpose: GN build for Android instrumentation tests covering the Java SDK sample. It defines a test library, test APK, and instrumentation runner target.

Important configuration: `perfetto_android_library("perfetto_test_lib")` with `SimpleInstrumentationTest.java`, deps on Android test common support and `../main:perfetto_lib`; `perfetto_android_app("perfetto_java_sdk_test_app")`; `perfetto_android_instrumentation_test("perfetto_java_sdk_instrumentation_test")` referencing both app/test app plus tradefed manifest/config. Integration role: complete Android test packaging pipeline. Risk/study note: whole block is gated by `enable_perfetto_android_java_sdk`.

## `sources/perfetto/src/java_sdk/test/PerfettoJavaSdkTest.xml`
Purpose: Tradefed configuration for running the instrumentation APK. It tells the test harness what APK to install and what package to execute.

Important configuration: `SuiteApkInstaller` with `cleanup-apks=true` and `test-file-name=perfetto_java_sdk_instrumentation_test.apk`; `AndroidJUnitTest` package `com.google.perfetto.sdk.test`. Integration role: Android build/test infra metadata, not runtime code. Study note: package must stay aligned with manifests and Java package declarations.

## `sources/perfetto/src/java_sdk/test/TestLibraryAndroidManifest.xml`
Purpose: minimal manifest for the Java test library component. It only establishes package and SDK floor.

Important configuration: package `com.google.perfetto.sdk.test`, `minSdkVersion="31"`. Integration role: merged into the test library/test app build graph. Study note: no instrumentation tag here because that lives in the app manifests.

## `sources/perfetto/src/java_sdk/test/java/com/google/perfetto/sdk/test/SimpleInstrumentationTest.java`
Purpose: device/instrumentation smoke test for the Java SDK sample. It verifies both tracing output creation and the `@CriticalNative` arithmetic call.

Important symbols: `testDoRunPerfettoMain`, `InstrumentationRegistry.getInstrumentation().getTargetContext()`, assertions on return code/file existence/file length, and `PerfettoExampleWrapper.incrementIntCritical(10) == 11`. Dependencies: AndroidX test runner/platform, JUnit, `PerfettoExampleWrapper`. Integration role: confirms Java/JNI/native library packaging actually works on-device. Risks/study notes: there is an unused static import `assertNotNull`; test only checks non-empty trace, not its semantic contents.

## `sources/perfetto/src/kallsyms/BUILD.gn`
Purpose: GN build file for kernel symbolization code, tests, and optional benchmarks. It separates production parser code from validation/perf harnesses.

Important configuration: `source_set("kallsyms")` builds `kernel_symbol_map` and `lazy_kernel_symbolizer`; `perfetto_unittest_source_set("unittests")` adds both unit test files; benchmarks are conditionally built behind `enable_perfetto_benchmarks`. Integration role: build boundary for kernel symbol lookup support used elsewhere in tracing. Study note: benchmark target also depends on `../base:test_support`.

## `sources/perfetto/src/kallsyms/kernel_symbol_map.cc`
Purpose: parses `/proc/kallsyms` into a compressed in-memory symbol table optimized for lookup speed and low memory. It tokenizes symbol names, delta-encodes addresses, varint-encodes symbol/token streams, and uses sparse indices.

Important symbols/algorithms: `ForEachSym` FSM parser over raw file contents; `Tokenize` preserves underscore structure; `KernelSymbolMap::TokenTable` stores tokens with high bit as terminator and sparse offset index; `Parse` filters to nonzero text symbols, strips ARM mapping symbols and `.cfi`/`.cfi_jt` suffixes, frequency-sorts tokens to favor short varints, and builds `buf_` plus `index_`; `Lookup` binary-searches sparse symbol index then linearly scans within `kSymIndexSampling`, reconstructing names from token IDs.

Dependencies: file utilities, paged memory, `protozero::proto_utils` varint helpers, logging/metatrace. Integration role: core symbol lookup engine used by `LazyKernelSymbolizer`. Risks/study notes: comments note ASCII-only token assumption and 128-char symbol truncation; 32-bit relative address storage assumes symbols fit within a 4 GiB span from `base_addr_`; large gaps beyond `kSymMaxSizeBytes` intentionally suppress false positives.

## `sources/perfetto/src/kallsyms/kernel_symbol_map.h`
Purpose: public API and detailed design documentation for the compressed kernel symbol map. The header explains the memory model and lookup strategy in unusual depth.

Important symbols: tunables `kSymIndexSampling`, `kTokenIndexSampling`; methods `Parse`, `Lookup`, `num_syms`, `addr_bytes`, `size_bytes`; nested `TokenTable` with `Add`, `Lookup`, `size_bytes`, `shrink_to_fit`. Integration role: parser/lookup interface consumed by symbolizer callers and benchmark/tests. Study note: comments are effectively the canonical design spec for the on-heap encoding.

## `sources/perfetto/src/kallsyms/kernel_symbol_map_benchmark.cc`
Purpose: benchmark harness for symbol-map load and lookup performance/memory tradeoffs. It sweeps token/symbol sparse-index sampling factors.

Important symbols/configuration: `BenchmarkArgs`, `IsBenchmarkFunctionalOnly`, `kExpectedSyms`, `BM_KallSymsFind`, `BM_KallSymsLoad`. It uses `BENCHMARK_FUNCTIONAL_TEST_ONLY` to avoid heavy data dependencies in CI and records memory usage in `state.counters["mem"]`.

Dependencies: Google Benchmark, test-data helpers, `KernelSymbolMap`. Integration role: tuning aid for compression/index parameters rather than functional runtime code. Risks/study notes: functional-only mode skips real parsing but still asserts lookup expectations conditionally, so it is more a smoke harness than a strict perf test in CI.

## `sources/perfetto/src/kallsyms/kernel_symbol_map_unittest.cc`
Purpose: unit tests for token storage, parser edge cases, and randomized/golden symbol round-tripping. It verifies both storage encoding and lookup semantics.

Important coverage: `TokenTable` basic IDs and invalid lookup, `ManyTokens` randomized ASCII payloads, `EdgeCases` for suffix stripping/underscore-preserving tokenization/truncation/bounds lookup, and `GoldenTest` randomized full-file reconstruction. Dependencies: temp files, string utilities/views, GTest. Integration role: correctness backstop for the custom compressed format. Study note: the tests reveal intended handling of names like `_five__.cfi` and exact truncation at 128 chars.

## `sources/perfetto/src/kallsyms/lazy_kernel_symbolizer.cc`
Purpose: lazily provisions and destroys a shared `KernelSymbolMap`, handling the privileged/readability concerns around `/proc/kallsyms`. It separates I/O/policy from the parser.

Important symbols/flows: `ParseInheritedAndroidKallsyms` uses inherited Android fd `ANDROID_FILE__proc_kallsyms` and `flock` on a separately opened `/proc/kallsyms` to serialize seqfile access; `ScopedKptrUnrestrict` temporarily lowers `/proc/sys/kernel/kptr_restrict` until addresses become visible; `GetOrCreateKernelSymbolMap` first tries inherited Android fd, else direct open under temporary unrestriction; `CanReadKernelSymbolAddresses` scans the first page for any nonzero address.

Dependencies: file utils, `KernelSymbolMap`, `flock`, `unistd`, thread checker. Integration role: shared symbolizer owner likely used by ftrace components. Risks/study notes: sysctl mutation is privileged and global to the system while in scope; `WriteKptrRestrict` does not verify full write length; inherited-fd logic assumes Android init cooperation and seqfile behavior described in comments.

## `sources/perfetto/src/kallsyms/lazy_kernel_symbolizer.h`
Purpose: declaration of the lazy/shared symbolizer wrapper. It exposes lifecycle control without forcing eager parse cost.

Important symbols: `GetOrCreateKernelSymbolMap`, `is_valid`, `Destroy`, and test hook `CanReadKernelSymbolAddresses`. Integration role: cheap shared object passed around to multiple readers that may need one common symbol map. Study note: thread-affinity is explicit; callers should not assume cross-thread safety.

## `sources/perfetto/src/kallsyms/lazy_kernel_symbolizer_unittest.cc`
Purpose: tests only the address-visibility heuristic used before parsing kallsyms. It distinguishes restricted all-zero files from readable ones with later nonzero addresses.

Important coverage: `CanReadKernelSymbolAddresses` with two temp-file fixtures `kRestrictedKallsyms` and `kUnrestrictedKallsyms`. Integration role: validates the policy gate for whether `kptr_restrict` lowering is needed. Study note: the unrestricted fixture starts with several zero-address lines, matching the implementation comment that first-line-only checks are insufficient.

## `sources/perfetto/src/kernel_utils/BUILD.gn`
Purpose: GN build file for kernel utility helpers. It currently exposes a syscall table library, a wakelock-error constants header-only target, and unit tests.

Important configuration: `source_set("syscall_table")` includes generated header; `source_set("kernel_wakelock_errors")` is header-only; `perfetto_unittest_source_set("unittests")` covers syscall table tests. Integration role: build packaging for kernel metadata helpers used elsewhere in Perfetto. Study note: `kernel_wakelock_errors` having no deps/sources beyond the header signals pure constant use.

## `sources/perfetto/src/kernel_utils/kernel_wakelock_errors.h`
Purpose: defines bitmask constants representing kernel wakelock data anomalies. It is a tiny ABI-like header of shared numeric flags.

Important symbols: `kKernelWakelockErrorZeroValue = 1`, `kKernelWakelockErrorNonMonotonicValue = 2`, `kKernelWakelockErrorImplausiblyLargeValue = 4`. Integration role: callers can OR these into an error field without requiring code linkage. Study note: values are powers of two, so intended composition is explicit.

## `sources/perfetto/src/kernel_utils/syscall_table.cc`
Purpose: runtime accessor for architecture-specific syscall name tables generated into `syscall_table_generated.h`. It chooses the correct static table and provides lookup by name or ID.

Important symbols: constructor switch over `Architecture`, `ArchFromString`, `FromCurrentArch`, `GetByName`, `GetById`. `FromCurrentArch` uses `uname().machine` only on Linux/Android; `GetByName` is linear scan across offsets, while `GetById` is O(1).

Dependencies: build-config OS guards, `<sys/utsname.h>` on Linux-like systems, generated table header. Integration role: utility for decoding syscall numeric IDs into names in trace-processing or analysis code. Risks/study notes: `GetByName` is intentionally simple but potentially costly if used heavily; unknown architectures produce an empty table rather than erroring.

## `sources/perfetto/src/kernel_utils/syscall_table.h`
Purpose: API definition for architecture-tagged syscall tables. It also sets a capacity contract for generated tables.

Important symbols: `kMaxSyscalls = 550`, `enum class Architecture`, templated `Load<Table>()`, constructors and lookup methods. Integration role: shared public interface over the generated static data blobs. Study note: `Load` uses `static_assert` against `kMaxSyscalls`, so generated-table growth beyond that becomes a compile-time failure.

## `sources/perfetto/src/kernel_utils/syscall_table_generated.h`
Purpose: generated static data file containing the packed syscall name string table and per-architecture offset arrays. It is the data backing `SyscallTable`.

Important structure: `kAllSyscalllNames` is one NUL-delimited concatenated string blob; structs `SyscallTable_arm64`, `SyscallTable_arm32`, `SyscallTable_x86`, and `SyscallTable_x86_64` expose `names` and `offsets[]`. Zero offsets mark missing/unimplemented IDs for a given arch, and offsets index into the shared string blob.

Dependencies: `stdint.h`, `syscall_table.h`. Integration role: compile-time metadata replacing dynamic parsing or platform headers. Risks/study notes: file size is large and mechanically generated; there is a visible typo in `kAllSyscalllNames` (triple `l`) but it is internal and harmless unless external code references the symbol name directly.
