## `sources/perfetto/buildtools/libbacktrace_config/backtrace-supported.h`
Build-time capability header for libbacktrace in Perfetto’s standalone build. It hard-codes `BACKTRACE_SUPPORTED=1`, disables malloc use with `BACKTRACE_USES_MALLOC=0`, and enables threads/data support; downstream backtrace sources use these macros to select code paths. Main risk is configuration drift if the embedded libbacktrace assumptions stop matching supported targets.

## `sources/perfetto/buildtools/libbacktrace_config/config.h`
Autoconf-style configuration shim for libbacktrace. `BACKTRACE_ELF_SIZE` switches between 32/64-bit on `__i386__`/`__ARMEL__`, most `HAVE_*` feature macros are forced on, and `_GNU_SOURCE` is enabled for GNU/Linux APIs like `dl_iterate_phdr`. Integration-wise this substitutes for generated config headers; risk is portability breakage on platforms where these headers/functions are not actually present.

## `sources/perfetto/buildtools/rustc-demangle-capi/rustc_demangle.h`
C++ stub for the `rustc-demangle-capi` crate used when building standalone `libunwindstack`. It exposes `rustc_demangle(const char*, char*, size_t*, int*)` but always returns `nullptr`, so callers get a linkable symbol without real demangling. Study note: this is a deliberate feature drop, so Rust symbol readability is sacrificed to simplify the build.

## `sources/perfetto/contrib/rust-sdk/Cargo.lock`
Workspace lockfile pinning all Rust crate versions and checksums. It shows the core stack: `perfetto-sdk`, `perfetto-sdk-sys`, proc-macro tooling (`syn`, `quote`, `proc-macro2`), FFI generation (`bindgen`, `cc`), and HTTP/TLS clients (`ureq`, `rustls`) used by examples. Risk surface is mostly dependency drift and native toolchain sensitivity; this file makes builds reproducible.

## `sources/perfetto/contrib/rust-sdk/Cargo.toml`
Workspace root for the Rust SDK subset. It enables resolver `2` and declares members for the core crate, FFI crate, proc-macros, extra proto crates, tracing bridge, and docs compile tests. Integration role is repository-level dependency resolution and shared lockfile ownership.

## `sources/perfetto/contrib/rust-sdk/docs-tests/Cargo.toml`
Private crate manifest dedicated to compiling documentation examples. It depends on the main SDK, derive macros, GPU proto extensions, and `tracing` integration pieces, but is marked `publish = false`. Study note: this is a cheap regression net for docs syntax and API drift, not runtime behavior.

## `sources/perfetto/contrib/rust-sdk/docs-tests/src/lib.rs`
Single-purpose crate body that turns a markdown document into crate-level docs via `include_str!`. Its only job is to make Rust doc code blocks in `docs/getting-started/rust-sdk.md` compile during workspace builds. Risk is path fragility: moving the doc file breaks this compile test immediately.

## `sources/perfetto/contrib/rust-sdk/perfetto-derive/Cargo.toml`
Manifest for the `perfetto-sdk-derive` proc-macro crate. It exposes a proc-macro library, defaults to `vendored`, forwards that feature to `perfetto-sdk`, and depends on `syn`, `quote`, and `proc-macro2` for parsing/generation. Integration role is macro-time instrumentation on top of the safe SDK.

## `sources/perfetto/contrib/rust-sdk/perfetto-derive/examples/derive.rs`
Example binary showing the `#[tracefn]` attribute in a realistic loop. It registers track-event categories, initializes the system backend, and instruments two functions, including one with `flush = true`. Risks visible in the example are intentional infinite looping and `unwrap()`/`assert_eq!` panics, which would also stress macro-generated begin/end event symmetry.

## `sources/perfetto/contrib/rust-sdk/perfetto-derive/src/lib.rs`
Implements the `#[tracefn]` proc macro. `MacroArgs::from_exprs` parses one string category plus optional `prefix = "..."`
and `flush = bool`; `tracefn` then wraps an `ItemFn` to emit `SliceBegin`/`SliceEnd` track events and record arguments as debug strings using `format!("{:?}", arg)`. Important risks: only typed function arguments are handled, argument types must implement `Debug`, and panics inside the wrapped body skip the generated `SliceEnd` because the end event is emitted after body execution.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/Cargo.toml`
Manifest for the GPU-specific proto extension crate. It is a non-proc-macro library layered over `perfetto-sdk`, reusing the SDK’s vendored feature and depending on `paste` plus an example target. Integration role is extending core Perfetto protobuf coverage without bloating the base crate.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/examples/gpu_counters.rs`
Example custom data source that emits GPU counter packets. It manually decodes `GpuCounterConfig` from raw protobuf bytes with `PbDecoder`, stores per-instance state in `Arc<Mutex<[Option<InstanceState>; 8]>>`, and periodically writes `GpuCounterEvent` plus descriptors when requested. Risks: malformed protobufs `panic!`, the instance table is fixed to 8 entries, and descriptor emission/state coordination is simplistic example code rather than hardened production logic.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/lib.rs`
Thin crate root for GPU proto bindings. It re-exports `pb_msg`, `pb_msg_ext`, and `pb_enum` from `perfetto-sdk` and exposes `pub mod protos`. Study note: this crate is mostly schema surface; serialization behavior lives in the shared macro/runtime implementation.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/common/data_source_descriptor.pz.rs`
Manual extension bindings for extra `DataSourceDescriptor` fields. `pb_msg_ext!` adds `gpu_counter_descriptor` at field `5`, and the `prelude` module re-exports the extension trait for ergonomic imports. Integration role is stitching GPU-only fields onto the base SDK’s generated `DataSourceDescriptor`.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/common/gpu_counter_descriptor.pz.rs`
Generated schema definitions for GPU counter descriptors. It defines enums for counter groups and measurement units plus messages like `GpuCounterDescriptor`, `GpuCounterDescriptorGpuCounterSpec`, and block/group specs. This is the core type layer used by GPU counter packets and descriptors; risk is schema drift if the generator and upstream proto diverge.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/common/mod.rs`
Autogenerated module index for `common` GPU proto files. It wires `data_source_descriptor.pz.rs` and `gpu_counter_descriptor.pz.rs` into the public module tree. Low risk; breakage here would mainly be naming/path mismatch after regeneration.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/config/data_source_config.pz.rs`
Manual extension file for GPU-related `DataSourceConfig` fields. It attaches `gpu_counter_config`, `vulkan_memory_config`, and `gpu_renderstages_config` to the base config message at fields `108`, `112`, and `133`. Integration role is critical for custom data source setup, as shown by the GPU counter example.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/config/gpu/gpu_counter_config.pz.rs`
Generated bindings for GPU counter configuration messages. Important symbols are `GpuCounterConfig`, nested instrumented sampling config/messages, and `ActivityNameFilterNameBase` for matching kernel/function names. Study note: this schema is richer than the example decoder, which only reads a subset of fields.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/config/gpu/gpu_renderstages_config.pz.rs`
Generated schema for render-stage tracing configuration. `GpuRenderStagesConfig` exposes `full_loadstore`, `low_overhead`, and `trace_metrics` toggles. Integration role is future/adjacent GPU data source configuration; no behavior is implemented here beyond the schema declaration.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/config/gpu/mod.rs`
Autogenerated module index for GPU config submessages. It groups counter, render-stage, and Vulkan memory configs under one namespace. This is structural glue for imports and regeneration.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/config/gpu/vulkan_memory_config.pz.rs`
Generated schema for Vulkan memory tracing config. `VulkanMemoryConfig` currently exposes `track_driver_memory_usage` and `track_device_memory_usage`. Integration role is enabling trace packet extensions that report Vulkan memory activity.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/config/mod.rs`
Autogenerated module index for config protobufs. It exposes the manual `data_source_config` extension module and nested `gpu` config namespace. Low-level but necessary for stable public paths.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/mod.rs`
Top-level GPU proto namespace. It publishes `common`, `config`, and `trace` subtrees and suppresses `clippy::module_inception` for the `trace` module layout. Integration-wise this is the crate’s main API surface.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/generic_kernel/generic_gpu_frequency.pz.rs`
Generated message schema for a generic GPU frequency event. `GenericGpuFrequencyEvent` contains `gpu_id` and `frequency_khz`. This provides a vendor-neutral trace packet payload for frequency reporting.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/generic_kernel/mod.rs`
Autogenerated module index for generic-kernel trace messages. It currently exposes only `generic_gpu_frequency`. Minimal structural file.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_counter_event.pz.rs`
Generated trace-event schema for GPU counters. It defines `InternedGpuCounterDescriptor`, `GpuCounterEvent`, and repeated `GpuCounterEventGpuCounter` items, matching the example writer’s usage. Integration role is the primary packet payload for `gpu.counters.example`.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_frequency_event.pz.rs`
Generated schema for GPU-specific frequency events. `GpuFrequencyEvent` duplicates the simple `gpu_id`/`frequency_khz` shape in the GPU namespace. Study note: both generic and GPU-specific frequency event types exist, so callers must choose the intended packet field.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_interned_data.pz.rs`
Manual extension of the base `InternedData` message for compute-kernel metadata. It adds `compute_kernels` and `compute_arg_names` at high field numbers `1000` and `1001`. Integration role is low-level interning support for render-stage/compute traces.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_log.pz.rs`
Generated schema for GPU log messages. It defines `GpuLogSeverity` and `GpuLog { severity, tag, log_message }`. This is a simple typed payload for driver/runtime log forwarding into traces.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_mem_event.pz.rs`
Generated schema for GPU memory total events. `GpuMemTotalEvent` carries `gpu_id`, `pid`, and `size`. It represents aggregate memory accounting rather than per-allocation detail.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_render_stage_event.pz.rs`
Large generated schema for GPU render/compute stage tracing. It defines enums for render-stage category and API plus many interned and runtime messages like `InternedComputeKernel`, `InternedGraphicsContext`, `GpuRenderStageEvent`, kernel launch shapes, and extra data/dimensions. This is one of the densest integration points: it supports rich GPU timeline packets, interning, and correlation fields, so schema/version drift would have broad downstream impact.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/gpu_track_event.pz.rs`
Manual extension of base `TrackEvent` for GPU correlation. It introduces `GpuApi`, `GpuCorrelation`, and adds `gpu_correlation` and `gpu_api` fields at `3000` and `3001`. Integration role is augmenting generic track events with GPU submission/wait relationships.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/mod.rs`
Autogenerated module index for GPU trace payloads. It collects counter, interning, log, memory, render-stage, track-event, and Vulkan event modules under one namespace. Structural only, but it defines the public import topology.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/vulkan_api_event.pz.rs`
Generated schema for Vulkan API events. It models object naming and queue submit records via `VulkanApiEventVkDebugUtilsObjectName` and `VulkanApiEventVkQueueSubmit`. Integration role is tracing Vulkan userspace API activity into Perfetto packets.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/gpu/vulkan_memory_event.pz.rs`
Generated schema for detailed Vulkan memory events. It includes enums for source, operation, and allocation scope plus `VulkanMemoryEvent` and nested annotations. Study note: this is the fine-grained complement to the simpler `GpuMemTotalEvent`.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/interned_data/interned_data.pz.rs`
Manual extension bindings for additional `InternedData` fields. It attaches Vulkan memory keys, graphics contexts, GPU specifications, and interned counter descriptors to the base message and re-exports a prelude extension trait. Integration role is enabling compact trace encoding for repeated GPU metadata.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/interned_data/mod.rs`
Autogenerated module index for trace interned-data extensions. It exposes only `interned_data.pz.rs`. Minimal structural file.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/mod.rs`
Top-level trace module for GPU protobuf additions. It groups generic-kernel, GPU, interned-data, system-info, and trace-packet namespaces. This is the entry point for packet payload imports used by examples.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/system_info/gpu_info.pz.rs`
Generated schema for static GPU inventory data. `GpuInfo` contains repeated `GpuInfoGpu` records with vendor/model/architecture/UUID/PCI info plus arbitrary key-value metadata. Integration role is system-description packets rather than live event streams.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/system_info/mod.rs`
Autogenerated module index for system-info protobufs. It currently exposes `gpu_info`. Pure namespace glue.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-gpu/src/protos/trace/trace_packet.pz.rs`
Manual extension of the base `TracePacket` with GPU payload fields. It wires packet IDs to `GpuCounterEvent`, `GpuRenderStageEvent`, `VulkanMemoryEvent`, `GpuLog`, `VulkanApiEvent`, `GpuMemTotalEvent`, `GpuInfo`, and `GenericGpuFrequencyEvent`, and exports a prelude extension trait. This is the main integration seam that lets GPU crates add packet writers on top of the base SDK’s `TracePacket`.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/Cargo.toml`
Manifest for the trace-processor proto extension crate. It mirrors the GPU crate pattern, layering on `perfetto-sdk`, enabling vendored by default, and adding `ureq` as a dev-dependency for the shell example. Integration role is representing trace processor RPC/summary/query schemas in Rust.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/examples/trace_processor_shell.rs`
Interactive example client for `trace_processor_shell -D` over HTTP protobuf endpoints. It hand-encodes `QueryArgs`, decodes `StatusResult` and `QueryResult` with `PbDecoder`, handles packed enums/varints, reconstructs row batches, and prints a simple SQL REPL. Risks: ad hoc decoding assumes current wire format details, unknown cell types collapse to `Null`, and argument parsing is intentionally minimal.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/lib.rs`
Crate root for trace-processor proto bindings. Like the GPU crate, it re-exports protobuf macros and exposes `pub mod protos`, with `clippy::module_inception` allowed for schema layout compatibility. It contains no runtime logic itself.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/common/descriptor.pz.rs`
Generated bindings for protobuf descriptor messages. It defines descriptor enums and messages such as `FieldDescriptorProto`, `DescriptorProto`, `FileDescriptorProto`, and `FileDescriptorSet`, which are used by trace processor RPCs that return metric descriptors. Study note: this is general protobuf meta-schema embedded so the Rust client can parse descriptor-bearing responses.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/common/mod.rs`
Autogenerated module index for common proto-descriptor bindings. It exposes `descriptor.pz.rs`. Structural only.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/mod.rs`
Top-level namespace for trace-processor related protobufs. It exports `common`, `perfetto_sql`, `trace_processor`, and `trace_summary`. This is the public import root for the example client and any future tooling.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/perfetto_sql/mod.rs`
Autogenerated module index for Perfetto SQL schemas. It currently exposes `structured_query.pz.rs`. Simple namespace glue.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/perfetto_sql/structured_query.pz.rs`
Generated schema for Perfetto’s structured-query model. It defines a large set of enums and messages for tables, filters, grouping, ordering, joins, unions, time ranges, interval operations, and templated SQL fragments. Integration role is declarative query construction and trace-summary spec composition; study note: the schema is rich enough that most consumer complexity will be in building valid combinations rather than serialization.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/trace_processor/metatrace_categories.pz.rs`
Generated enum for trace processor metatrace categories. The values are bitmask-like flags such as `QUERY_TIMELINE`, `DB`, and `ALL`. This feeds RPC arguments that enable internal trace processor self-tracing.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/trace_processor/mod.rs`
Autogenerated module index for trace processor RPC schemas. It exposes metatrace categories and the main `trace_processor.pz.rs` definitions. Structural file with low direct risk.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/trace_processor/trace_processor.pz.rs`
Core generated RPC schema for trace processor communication. It defines API versions, query result cell typing, summarizer RPCs, trace summary requests/results, metric computation, reset/register/status/query messages, and the `TraceProcessorRpc` envelope/stream. This file is the key ABI contract for any typed client; risks are compatibility breaks when server API versions move faster than the generated bindings.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/trace_summary/file.pz.rs`
Generated schema for trace summaries and summary specs. It links summary metadata and metric bundles with `PerfettoSqlStructuredQuery` and `TraceMetricV2*` definitions. Integration role is the high-level result/config layer used by summarizer and summary RPCs.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/trace_summary/mod.rs`
Autogenerated module index for trace summary protobufs. It exposes `file` and `v2_metric`. Pure organization.

## `sources/perfetto/contrib/rust-sdk/perfetto-protos-trace-processor/src/protos/trace_summary/v2_metric.pz.rs`
Generated schema for metric-v2 bundles and specs. It defines dimension types, uniqueness, units, polarity, row value/dimension containers, template specs, and interned dimension specs. Study note: this is a fairly opinionated data model for post-processing metrics, not just raw trace transport.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/Cargo.toml`
Manifest for the low-level FFI crate. It uses `build.rs`, defaults to `vendored`, optionally enables runtime bindgen generation, and includes native source/header assets in the package. Integration role is raw ABI exposure for the safe `perfetto-sdk` crate.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/build.rs`
Build script that either compiles vendored `libperfetto_c` or links against an external shared library. Important knobs are `PERFETTO_SYS_INCLUDE_DIR`, `PERFETTO_SYS_LIB_DIR`, `PERFETTO_SYS_LIB_DEBUG`, `CXX`, and optional `bindgen`; it also compiles an `atomic_bool_check.cc` probe to enforce ABI assumptions about atomic bool layout. Risks are native toolchain dependence, environment-sensitive behavior, and the hard failure when the amalgamated source file is missing.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/atomic.h`
C/C++ compatibility shim for atomics in the public ABI. `PERFETTO_ATOMIC(TYPE)` maps to `std::atomic<T>` in C++ and `_Atomic(T)` in C, with load/store/memory-order macro aliases layered on top. This header underpins the ABI assumption later checked by `build.rs`; if compilers stop being layout-compatible here, the FFI becomes unsafe.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/backend_type.h`
Defines backend-selection constants for the public C ABI. `PERFETTO_BACKEND_IN_PROCESS` and `PERFETTO_BACKEND_SYSTEM` are bit flags combined into `PerfettoBackendTypes`. Integration role is producer/session initialization configuration across the FFI boundary.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/data_source_abi.h`
Main C ABI surface for custom Perfetto data sources. It declares opaque state structs, lifecycle callbacks (`OnSetup`, `OnStart`, `OnStop`, `OnDestroy`, `OnFlush`), custom TLS/incremental state hooks, registration/configuration functions, iterator-based tracing, packet begin/end, and explicit async stop/flush postponement handles. This is central integration machinery for the safe Rust `data_source` layer; risks are ownership and concurrency mistakes, since callbacks may run on arbitrary threads and many functions rely on strict lock/iterator discipline.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/export.h`
Visibility/export macro header for the public ABI. `PERFETTO_SDK_EXPORT` resolves to DLL import/export attributes unless disabled for static linking, keyed off `PERFETTO_SHLIB_SDK_IMPLEMENTATION` and `PERFETTO_SDK_DISABLE_SHLIB_EXPORT`. ABI relevance is high on Windows/shared-library builds.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/heap_buffer.h`
C ABI for a heap-backed protobuf serialization buffer. It exposes create/copy/destroy operations around a caller-owned `PerfettoStreamWriter`. Integration role is easy off-trace packet serialization, used by Rust examples to build config/query protobufs in memory.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/pb_decoder_abi.h`
C ABI for protobuf field decoding from a contiguous buffer. It defines `PerfettoPbDecoder`, status codes, wire-type-specific field storage, and parse/skip entry points. This is the low-level basis for the Rust `pb_decoder` wrapper and the examples’ manual config/result parsing.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/producer_abi.h`
C ABI for producer/backend initialization and trigger activation. Important symbols are `PerfettoProducerBackendInitArgs*`, setters like `PerfettoProducerBackendInitArgsSetShmemSizeHintKb`, system/in-process init functions, and `PerfettoProducerActivateTriggers`. Integration role is global backend setup before emitting trace data.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/stream_writer_abi.h`
Low-level protozero stream-writer ABI. `PerfettoStreamWriter` exposes raw chunk pointers and counters, while functions manage chunk rollover, slow-path appends, reserved bytes, and patch annotations for deferred size backfilling. This is binary-tooling-critical because many higher-level Rust protobuf helpers sit directly on this writer contract.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/tracing_session_abi.h`
C ABI for controlling trace sessions. It provides creation for system/in-process sessions, setup, async/blocking start/stop/flush, callback registration, trace reading, and destruction. Integration role is driving capture lifecycle from Rust examples; risks are callback threading and the need to respect blocking vs async semantics.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/track_event_abi.h`
Base C ABI for track-event categories, timestamps, registered tracks, and event types. Important symbols include `PerfettoTeInit`, `PerfettoTeCategoryDescriptor`, category registration/publishing/callback APIs, `PerfettoTeGetTimestamp`, `perfetto_te_process_track_uuid`, and the `PerfettoTeType` enum. This is the foundational ABI that both high-level and low-level event emission layers build on.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/track_event_hl_abi.h`
High-level C ABI for emitting track events in one call. It defines a tagged union model for proto fields, track/timestamp/counter/debug-arg/flow extras, nested track descriptions, and `PerfettoTeHlEmitImpl`. Integration role is code-size-friendly event emission for common cases; risk is complexity of the tagged-union API and strict null-terminated-array conventions.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/track_event_ll_abi.h`
Low-level track-event ABI for manual packet serialization. It exposes iterators over enabled data-source instances, dynamic-category checks, track interning helpers, and incremental-state queries like `PerfettoTeLlImplTrackSeen`. This is more flexible than the HL API but places far more correctness burden on the caller.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/src/bindings.rs`
Checked-in bindgen output for the public ABI headers. It mirrors constants, opaque structs, `repr(C)` layouts, extern functions, callback signatures, unions, and globals needed by Rust callers when the `bindgen` feature is off. Main risk is header/binding drift: this file must match the shipped headers and linked library version to avoid UB.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/src/lib.rs`
FFI crate root that includes generated or checked-in bindings and documents the safety model. The two tests exercise minimal backend initialization plus `PerfettoTeInit` and `PerfettoDsImplRegister`, using `Once` to share global producer setup. Study note: the crate intentionally stays raw and unsafe; all ergonomic guarantees are deferred to the higher-level crate.

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/wrapper.h`
Single bindgen entry header that includes the selected public ABI headers. Its role is to give bindgen a stable umbrella header instead of many separate parse roots. Risk is mostly omission: newly added ABI headers must be listed here to appear in generated Rust bindings.

## `sources/perfetto/contrib/rust-sdk/perfetto/Cargo.toml`
Manifest for the safe-ish Rust SDK layer. It depends on `perfetto-sdk-sys`, `bitflags`, `paste`, and `thiserror`, exposes examples, and forwards the `vendored` feature to the sys crate while also defining an `intrinsics` feature. Integration role is the main public crate consumed by docs, examples, and extension crates.

## `sources/perfetto/contrib/rust-sdk/perfetto/examples/data_source.rs`
Example program for defining and running a custom data source through the safe Rust wrapper. It demonstrates manual protobuf config decoding, lifecycle callbacks, incremental-state handling, async stop postponement via `StopGuard`, packet construction with nested test payloads, and explicit flush on stop completion. Risks are example-style shortcuts: `panic!` on decode errors, infinite loop, fixed instance tables, and heavy mutex use in callbacks.

## `sources/perfetto/contrib/rust-sdk/perfetto/examples/tracing_session.rs`
Example of end-to-end in-process tracing session setup and trace file export. It builds a `TraceConfig` protobuf with `HeapBuffer`/`PbMsgWriter`, initializes track events and categories, emits instant/scoped events, stops the session, and writes captured bytes to `example.pftrace`. Study note: this shows how the crate’s protobuf builders, producer API, event macros, and tracing-session wrapper fit together.

## `sources/perfetto/contrib/rust-sdk/perfetto/examples/track_event.rs`
Feature tour for track-event APIs. It covers category callbacks, registered named/counter tracks, flows, explicit timestamps, named tracks, raw proto field injection, proto-defined tracks, integer/double counters, and repeated emission in a loop after backend/category initialization. Risks are mostly instructional: infinite loop, system-backend dependency, and a wide API surface that depends on correct category registration and track identity management.
