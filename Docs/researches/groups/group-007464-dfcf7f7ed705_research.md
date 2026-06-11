## `sources/perfetto/include/perfetto/protozero/proto_decoder.h`
- Purpose: schema-agnostic protobuf decode surface plus typed front-end for generated `pbzero` decoders; optimized for no allocation on the hot path except typed-decoder heap fallback.
- Key symbols: `ProtoDecoder` cursor API (`ReadField`, `FindField`, `Reset`); `RepeatedFieldIterator`, `PackedRepeatedFieldIterator`, `UnifiedRepeatedFieldIterator`; `TypedProtoDecoderBase` field table with `fields_`, `num_fields_`, `size_`, `capacity_`; `TypedProtoDecoder<MAX_FIELD_ID>` stack-first storage with `PROTOZERO_DECODER_INITIAL_STACK_CAPACITY`.
- Dependencies/integration: depends on `Field`, `proto_utils::ProtoWireType`, varint parsing, `PERFETTO_DCHECK`; intended as substrate for generated typed decoders and repeated/packed field access.
- Risks/study notes: non-recursive by design, so callers must manually descend into length-delimited submessages; packed iteration assumes little-endian and well-formed element sizing; unified repeated access treats length-delimited as packed, so wrong accessor choice can misread data; move support has subtle pointer rebasing via `MaybeCopyOnStackStorage`.

## `sources/perfetto/include/perfetto/protozero/proto_utils.h`
- Purpose: core protobuf encoding/typing helpers shared by protozero internals.
- Key symbols: `ProtoWireType`, `ProtoSchemaType`, `ProtoSchemaToString`, `ProtoSchemaToWireType`, tag helpers (`GetTagFieldId`, `MakeTag*`), ZigZag encode/decode, `WriteVarInt`, `WriteRedundantVarInt`, `ParseVarInt`, `FieldMetadata`.
- Dependencies/integration: forwards low-level varint parsing to public C helper `PerfettoPbParseVarInt`; bridges internal schema metadata to wire encoding for decoders/writers/generators.
- Risks/study notes: `kGroup` is mapped opaquely to length-delimited because protozero does not model deprecated groups; signed right-shift assumptions are guarded with `static_assert`; redundant varint write is intentionally non-canonical for later backfill.

## `sources/perfetto/include/perfetto/protozero/root_message.h`
- Purpose: convenience wrapper that gives a `Message`-derived protozero message its own default `MessageArena`.
- Key symbols: `template <typename T> class RootMessage`, constructor calling `T::Reset(nullptr, &root_arena_)`, `Reset(ScatteredStreamWriter*)`.
- Dependencies/integration: sits on top of `message.h` and `message_arena.h`; used by higher-level buffering helpers to hand out root messages without separate arena plumbing.
- Risks/study notes: copy/move are deleted because nested message pointers would become invalid; `Reset` explicitly calls `Message::Reset`, so behavior depends on `T` inheriting correctly from `Message`.

## `sources/perfetto/include/perfetto/protozero/scattered_heap_buffer.h`
- Purpose: heap-backed implementation of `ScatteredStreamWriter::Delegate`, plus a one-object helper for serializing protozero messages into growable buffers.
- Key symbols: `ScatteredHeapBuffer::Slice` ownership/used-range accounting; buffer APIs `GetSlices`, `StitchSlices`, `StitchAsUniquePtr`, `GetRanges`, `Reset`; `HeapBuffered<T>` wrapper with `SerializeAs*` and `Reset`.
- Dependencies/integration: depends on `ScatteredStreamWriter`, `RootMessage`, and contiguous memory range semantics; suitable for tests/utilities/manual serialization.
- Risks/study notes: caller must set `writer_` on the buffer for accurate slice usage accounting; `SerializeAs*` finalizes the message before materialization; `Reset` keeps one cached slice, so memory is not fully released.

## `sources/perfetto/include/perfetto/protozero/scattered_stream_null_delegate.h`
- Purpose: sink delegate that hands the writer a reusable heap chunk while discarding semantic output, useful when serialized bytes are intentionally ignored.
- Key symbols: `ScatteredStreamWriterNullDelegate`, constructor chunk sizing, `GetNewBuffer()`.
- Dependencies/integration: implements `ScatteredStreamWriter::Delegate`; uses one owned `chunk_`.
- Risks/study notes: header exposes only the contract, not allocation/reuse policy details; effective behavior depends on implementation not shown here.

## `sources/perfetto/include/perfetto/protozero/scattered_stream_writer.h`
- Purpose: append-only writer over possibly non-contiguous storage, abstracting chunk transitions for protobuf encoding.
- Key symbols: `Delegate` with `GetNewBuffer` and patch tracking (`AnnotatePatch`, `kPatchSize`); write APIs (`WriteByte`, `WriteBytes`, `ReserveBytes`, `Rewind`, `Reset`, `Extend`); accounting via `written_previously_`.
- Dependencies/integration: used by protozero/public protobuf encoders; delegate owns chunk acquisition and deferred patch relocation.
- Risks/study notes: fast paths assume correct initialization and sufficient space; `WriteBytes` suppresses UBSan around null-pointer arithmetic for speed; `ReserveBytes` requires requested size to fit a single delegate chunk.

## `sources/perfetto/include/perfetto/protozero/static_buffer.h`
- Purpose: fixed-size `ScatteredStreamWriter` delegate and convenience wrappers for serializing into caller-owned or stack buffers.
- Key symbols: `StaticBufferDelegate`, `StaticBuffered<T>`, `StackBuffered<T, N>`, `Finalize()`.
- Dependencies/integration: uses `RootMessage` and `ScatteredStreamWriter`; intended for bounded-size serialization where expansion is forbidden.
- Risks/study notes: no growth support, so overruns become `CHECK` failures in implementation; `Finalize()` is the only supported way to learn encoded size; stack buffer bytes are intentionally left uninitialized until written.

## `sources/perfetto/include/perfetto/public/BUILD.gn`
- Purpose: GN packaging for public Perfetto headers into `base`, `protozero`, and aggregate `public` source sets.
- Key symbols/config: `source_set("base")` exports `compiler.h`; `source_set("protozero")` exports `pb_utils.h`; `source_set("public")` aggregates C API/front-end headers and depends on `:base`, `:protozero`, `./abi:public`, `./protos`.
- Dependencies/integration: this is the top-level public include surface composition.
- Risks/study notes: dependency layering shows public headers rely on ABI and generated proto headers; consumers picking only subsets need matching deps.

## `sources/perfetto/include/perfetto/public/abi/BUILD.gn`
- Purpose: GN split for ABI-stable public C headers.
- Key symbols/config: `source_set("base")` for `atomic.h`/`export.h`; `source_set("public")` for producer, tracing, stream-writer, decoder, and track-event ABI headers.
- Dependencies/integration: keeps ABI headers factored from convenience wrappers in `include/perfetto/public`.
- Risks/study notes: build graph implies ABI base is intentionally minimal to support C consumers and shared-library boundaries.

## `sources/perfetto/include/perfetto/public/abi/atomic.h`
- Purpose: cross-language atomic abstraction that normalizes C11 and C++11 atomic syntax/macros.
- Key symbols: `PERFETTO_ATOMIC(TYPE)`, load/store macro aliases, memory-order aliases.
- Dependencies/integration: included by ABI headers so the same public structs can compile as C or C++.
- Risks/study notes: explicitly assumes C11 and C++11 atomic binary compatibility even though standards do not guarantee it; that is an ABI-sensitive assumption.

## `sources/perfetto/include/perfetto/public/abi/backend_type.h`
- Purpose: stable C enum-style flags for choosing producer backends.
- Key symbols: `PERFETTO_BACKEND_IN_PROCESS`, `PERFETTO_BACKEND_SYSTEM`, `typedef uint32_t PerfettoBackendTypes`.
- Dependencies/integration: consumed by higher-level producer init wrapper.
- Risks/study notes: simple bitmask ABI; future backends would need new flag values without breaking existing semantics.

## `sources/perfetto/include/perfetto/public/abi/data_source_abi.h`
- Purpose: core C ABI for defining, registering, iterating, and tracing Perfetto data sources.
- Key symbols: opaque impl structs (`PerfettoDsImpl`, `PerfettoDsTracerImpl`, etc.); lifecycle callbacks (`OnSetup`, `OnStart`, `OnStop`, `OnDestroy`, `OnFlush`); custom TLS/incremental state hooks; registration/configuration functions; trace iteration and packet begin/end APIs.
- Dependencies/integration: depends on export macros, atomics, and `stream_writer_abi.h`; this is the ABI layer wrapped by `public/data_source.h` and track-event low/high-level APIs.
- Risks/study notes: many callbacks may run on arbitrary threads; stop/flush callbacks warn against blocking and expose explicit postpone/complete protocol; instance-lock APIs require strict acquire/release pairing; ABI is opaque so struct layout stability matters only for exposed iterator/field structs.

## `sources/perfetto/include/perfetto/public/abi/export.h`
- Purpose: symbol visibility control for the Perfetto SDK shared library.
- Key symbols/config: `PERFETTO_INTERNAL_DLL_EXPORT`, `PERFETTO_INTERNAL_DLL_IMPORT`, `PERFETTO_SDK_EXPORT`, gating macros `PERFETTO_SDK_DISABLE_SHLIB_EXPORT` and `PERFETTO_SHLIB_SDK_IMPLEMENTATION`.
- Dependencies/integration: used across all public ABI declarations.
- Risks/study notes: comments mention `PERFETTO_SDK_SHLIB_IMPLEMENTATION` but code checks `PERFETTO_SHLIB_SDK_IMPLEMENTATION`; worth verifying this naming is intentional, because mismatch would silently break export/import annotations.

## `sources/perfetto/include/perfetto/public/abi/heap_buffer.h`
- Purpose: ABI-stable heap buffer object for protobuf serialization through `PerfettoStreamWriter`.
- Key symbols: opaque `PerfettoHeapBuffer`; `Create`, `CopyInto`, `Destroy`.
- Dependencies/integration: wraps stream-writer ABI for C callers; used by `public/data_source.h` when building serialized descriptors.
- Risks/study notes: lifetime couples the heap buffer and the caller-owned `PerfettoStreamWriter`; header does not expose size query, so callers must track written bytes separately.

## `sources/perfetto/include/perfetto/public/abi/pb_decoder_abi.h`
- Purpose: C ABI for streaming decode of protobuf buffers one field at a time.
- Key symbols: `PerfettoPbDecoder`, `PerfettoPbDecoderStatus`, `PerfettoPbDecoderField`, `PerfettoPbDecoderParseField`, `PerfettoPbDecoderSkipField`.
- Dependencies/integration: wrapped by `public/pb_decoder.h`; field union mirrors wire-type-specific payload views.
- Risks/study notes: only a flat field parser; nested messages stay opaque as delimited slices; callers must inspect `status` and `wire_type` carefully before reading union members.

## `sources/perfetto/include/perfetto/public/abi/producer_abi.h`
- Purpose: C ABI for initializing tracing producers and activating triggers.
- Key symbols: opaque `PerfettoProducerBackendInitArgs`; creation/tuning/destruction functions; `PerfettoProducerSystemInit`, `PerfettoProducerInProcessInit`, `PerfettoProducerActivateTriggers`.
- Dependencies/integration: wrapped by `public/producer.h`.
- Risks/study notes: initialization is idempotent but may ignore later args; `trigger_names` must be null-terminated pointer array, an ABI detail easy to misuse from C.

## `sources/perfetto/include/perfetto/public/abi/stream_writer_abi.h`
- Purpose: ABI representation of a proto stream writer over a current chunk plus slow-path helper calls.
- Key symbols: `PerfettoStreamWriter` layout (`impl`, `begin`, `end`, `write_ptr`, `written_previously`); update/new-chunk/append/reserve/patch functions; `PERFETTO_STREAM_WRITER_PATCH_SIZE`.
- Dependencies/integration: backing for `public/stream_writer.h`, `pb_msg.h`, heap-buffer APIs, and data-source packet emission.
- Risks/study notes: struct layout is explicitly public and therefore ABI-critical; callers may manipulate `write_ptr`, so implementation must tolerate mixed inline/ABI operations.

## `sources/perfetto/include/perfetto/public/abi/thread_utils_abi.h`
- Purpose: ABI-stable thread-id typedef selection and thread-id getter.
- Key symbols: platform-specific `PerfettoThreadId`; `PerfettoGetThreadIdImpl`.
- Dependencies/integration: wrapped by public thread utilities elsewhere; portable typedef logic is encoded here.
- Risks/study notes: returned type width/representation vary significantly by platform (`pid_t`, `uint64_t`, `pthread_t`, zircon koid), so consumers must not assume cross-platform comparability beyond equality use.

## `sources/perfetto/include/perfetto/public/abi/tracing_session_abi.h`
- Purpose: C ABI for creating, controlling, flushing, reading, and destroying tracing sessions.
- Key symbols: opaque `PerfettoTracingSessionImpl`; create/setup/start/stop functions; async stop/flush/read callbacks; blocking and async variants.
- Dependencies/integration: higher-level public session wrappers would build on this ABI.
- Risks/study notes: read callback is chunked and may be called repeatedly with `has_more`; async callbacks run on internal threads; flush semantics are documented as visibility fences, not durability guarantees.

## `sources/perfetto/include/perfetto/public/abi/track_event_abi.h`
- Purpose: shared ABI definitions for track-event categories, timestamps, tracks, and event kinds.
- Key symbols: category descriptor/impl, `perfetto_te_any_categories`, enabled atomics, category callbacks, timestamp enums and `PerfettoTeGetTimestamp`, `PerfettoTeRegisteredTrackImpl`, `PerfettoTeType`.
- Dependencies/integration: base layer for both high-level and low-level track-event ABIs.
- Risks/study notes: category descriptors must outlive registration; enabled-state is exposed as atomic pointer for fast-path checks; timestamp mode constants are encoded numerically and appear wire-format-aligned.

## `sources/perfetto/include/perfetto/public/abi/track_event_hl_abi.h`
- Purpose: compact high-level ABI for emitting common track events without manual protobuf serialization.
- Key symbols: proto field tagged unions (`PerfettoTeHlProtoField*`), extra parameter tagged unions (`PerfettoTeHlExtra*`), nested track descriptors, single entrypoint `PerfettoTeHlEmitImpl`.
- Dependencies/integration: builds on track-event/data-source ABIs and expects null-terminated pointer arrays for variable-length argument lists.
- Risks/study notes: flexible but array-terminated API is error-prone in C; field/extra discriminators must match union arm exactly; interned-string support is partial and depends on `interned_type_id`.

## `sources/perfetto/include/perfetto/public/abi/track_event_ll_abi.h`
- Purpose: lower-level track-event ABI that exposes iteration over active track-event instances and interning utilities while leaving packet serialization to the caller.
- Key symbols: opaque per-instance TLS/incremental state types; `PerfettoTeLlImplIterator`; `Begin/Next/Break`; `DynCatEnabled`, `TrackSeen`, `Intern`.
- Dependencies/integration: thin specialization over generic data-source iteration plus track-event incremental state.
- Risks/study notes: manual iteration must always be completed or explicitly broken; low-level path trades code size for flexibility and exposes more room for caller protocol mistakes.

## `sources/perfetto/include/perfetto/public/compiler.h`
- Purpose: compiler-compatibility macro layer shared by public headers.
- Key symbols: branch prediction (`PERFETTO_LIKELY`, `PERFETTO_UNLIKELY`), C/C++ cast helpers, `PERFETTO_NULL`, inline/no-inline macros, `PERFETTO_HAS_BUILTIN`.
- Dependencies/integration: foundational header for both ABI and convenience layers.
- Risks/study notes: `PERFETTO_ALWAYS_INLINE` is intentionally disabled on GCC due to false-positive failures; macros are chosen to keep headers dual-language compatible.

## `sources/perfetto/include/perfetto/public/data_source.h`
- Purpose: C convenience wrapper over the data-source ABI, including registration, fast-path enabled checks, active-instance iteration, and trace-packet helpers.
- Key symbols: `PerfettoDs`, `PERFETTO_DS_INIT`, `PerfettoDsParams` and `PerfettoDsParamsDefault`, `PerfettoDsRegister`, `PerfettoDsTracerIterator`, `PERFETTO_DS_TRACE`, packet begin/end helpers.
- Dependencies/integration: serializes a `DataSourceDescriptor` with heap-buffer + protobuf helpers; wraps ABI iteration and packet APIs with inline ergonomics.
- Risks/study notes: registration allocates and copies a serialized descriptor via heap buffer; enabled fast path uses relaxed atomic load; macro loop must not be exited with raw `break` because iterator cleanup requires `PERFETTO_DS_TRACE_BREAK`.

## `sources/perfetto/include/perfetto/public/fnv1a.h`
- Purpose: small inline 64-bit FNV-1a hash helper.
- Key symbols: `PerfettoFnv1a`.
- Dependencies/integration: only depends on compiler cast macro; likely used for stable hashing/interning keys.
- Risks/study notes: straightforward byte-wise hash, no salting or cryptographic guarantees.

## `sources/perfetto/include/perfetto/public/pb_decoder.h`
- Purpose: inline iterator-style wrapper around protobuf decoder ABI plus typed field extractors.
- Key symbols: `PerfettoPbDecoderIterator`, `IterateBegin`, `IterateNestedBegin`, `IterateNext`, getters for `Uint32/Int32/Uint64/Int64/Bool/Float/Double`.
- Dependencies/integration: depends on `pb_decoder_abi.h`, wire-type constants from `pb_utils.h`, and cast macros.
- Risks/study notes: getters intentionally allow coercions across wire types (`fixed64` to `uint32`, `fixed32` to `double`, etc.); caller must decide whether that permissiveness matches schema expectations.

## `sources/perfetto/include/perfetto/public/pb_macros.h`
- Purpose: macro DSL for defining C structs and inline setters for protobuf messages/enums generated or handwritten in the public C API.
- Key symbols: `PERFETTO_PB_MSG`, `PERFETTO_PB_MSG_DECL`, `PERFETTO_PB_FIELD`, `PERFETTO_PB_EXTENSION_FIELD`, enum macros; internal setter/name concatenation macros for STRING/VARINT/ZIGZAG/FIXED32/FIXED64/MSG/PACKED.
- Dependencies/integration: builds on `pb_msg.h`, `pb_packed.h`, `pb_utils.h`, and `compiler.h`; all `.pzc.h` headers are authored with these macros.
- Risks/study notes: macro-generated API names are part of the public surface; STRING and PACKED fields expose begin/end nested-message helpers rather than only copy-in setters; memcpy-based fixed encoders avoid aliasing issues.

## `sources/perfetto/include/perfetto/public/pb_msg.h`
- Purpose: inline protobuf message writer built on `PerfettoStreamWriter`, including nested-message size backpatching.
- Key symbols: `PerfettoPbMsgWriter`, `PerfettoPbMsg`, `PerfettoPbMsgInit`, `Patch/PatchStack`, append helpers for bytes/varints/fixed/types, `BeginNested`, `EndNested`, `Finalize`; `PROTOZERO_MESSAGE_LENGTH_FIELD_SIZE` fixed at 4.
- Dependencies/integration: central public serialization primitive used by generated `.pzc.h` setters, data-source registration, packed helpers, and likely other manual serializers.
- Risks/study notes: nested messages reserve a fixed 4-byte redundant varint slot and backfill later; `PatchStack` handles reserved size fields that reside in the current chunk before chunk rollover; `Finalize` recursively closes open nested messages, so callers must avoid double-ending manually.

## `sources/perfetto/include/perfetto/public/pb_packed.h`
- Purpose: typed helpers for zero-copy serialization of packed repeated protobuf fields using nested-message mechanics.
- Key symbols: `PerfettoPbPackedMsg*` structs for integer, zigzag, fixed, float, and double variants; corresponding `Append` functions.
- Dependencies/integration: used through `PERFETTO_PB_FIELD(..., PACKED, ...)` begin/end accessors in generated/public message definitions.
- Risks/study notes: packed encoding still pays the generic 4-byte reserved-length overhead; appenders rely on caller choosing the correct packed helper type matching schema encoding.

## `sources/perfetto/include/perfetto/public/pb_utils.h`
- Purpose: low-level public protobuf encoding/decoding helpers for C/C++ consumers.
- Key symbols: `PerfettoPbWireType`, `PerfettoPbMakeTag`, varint size constants, `PerfettoPbWriteVarInt`, `PerfettoPbWriteFixed32/64`, `PerfettoPbParseVarInt`, ZigZag encode/decode, float/double bit-cast helpers.
- Dependencies/integration: foundational for `pb_msg.h`, public decoder wrapper, and ABI bridging.
- Risks/study notes: parse returns `start` on failure, so callers must distinguish zero-byte advancement; right-shift assumptions are guarded with `static_assert` when available; comments on fixed64 helper say “fixed32” once, an obvious doc typo but not code impact.

## `sources/perfetto/include/perfetto/public/producer.h`
- Purpose: inline convenience wrapper for producer initialization and single-trigger activation.
- Key symbols: `PerfettoProducerInitArgs`, `PERFETTO_PRODUCER_INIT_ARGS_INIT`, `PerfettoProducerInit`, `PerfettoProducerActivateTrigger`.
- Dependencies/integration: consumes backend flags and producer ABI functions.
- Risks/study notes: the wrapper always allocates/destroys `PerfettoProducerBackendInitArgs` even if no backend is selected; backends are bitwise combinable and initialized independently.

## `sources/perfetto/include/perfetto/public/protos/BUILD.gn`
- Purpose: GN target enumerating generated public `.pzc.h` protobuf definitions.
- Key symbols/config: `source_set("protos")` listing common/config/trace/track-event generated headers.
- Dependencies/integration: public headers depend on this target for schema-specific message/enum accessors.
- Risks/study notes: list establishes which generated schemas are part of the supported public surface in this subset.

## `sources/perfetto/include/perfetto/public/protos/common/builtin_clock.pzc.h`
- Purpose: generated public enum for built-in clock identifiers.
- Key symbols: `enum perfetto_protos_BuiltinClock` with values like `REALTIME`, `MONOTONIC`, `BOOTTIME`, `TSC`, `TRACE_FILE`, `MAX_ID`.
- Dependencies/integration: included by trace-config and clock-snapshot generated headers.
- Risks/study notes: numeric values are wire-visible and must remain stable for compatibility.

## `sources/perfetto/include/perfetto/public/protos/common/data_source_descriptor.pzc.h`
- Purpose: generated message definition for `DataSourceDescriptor`.
- Key symbols: message `perfetto_protos_DataSourceDescriptor`; fields for `name`, `id`, notify flags, `handles_incremental_state_clear`, `no_flush`, `protovm_program`, and optional descriptor submessages.
- Dependencies/integration: used directly by `PerfettoDsRegister` to describe a data source to the producer/service.
- Risks/study notes: `protovm_program` is declared as `MSG perfetto_protos_VmProgram` but `PerfettoDsRegister` appends raw bytes to that field number; this is compatible only if the payload is already the serialized submessage.

## `sources/perfetto/include/perfetto/public/protos/common/semantic_type.pzc.h`
- Purpose: generated enum of semantic type labels.
- Key symbols: `perfetto_protos_SemanticType` entries `UNSPECIFIED`, `ATRACE`, `JOB`, `WAKELOCK`.
- Dependencies/integration: referenced in trace-config string-filter rules.
- Risks/study notes: tiny shared enum; semantics are external to this header.

## `sources/perfetto/include/perfetto/public/protos/config/data_source_config.pzc.h`
- Purpose: generated `DataSourceConfig` schema surface with a very wide field set for service-to-producer configuration.
- Key symbols: nested enums `SessionInitiator`, `BufferExhaustedPolicy`; top-level fields for generic config (`name`, buffers, durations, policies, IDs) plus many source-specific submessages (`ftrace_config`, `track_event_config`, `protovm_config`, etc.).
- Dependencies/integration: this is the likely payload seen by `PerfettoDsOnSetupCb` as serialized bytes; ties public data-source ABI to service config schema.
- Risks/study notes: massive sparse field numbering with many forward declarations; only declarations are present here, so consumers need matching generated headers for nested configs they actually inspect.

## `sources/perfetto/include/perfetto/public/protos/config/protovm/protovm_config.pzc.h`
- Purpose: generated minimal config message for ProtoVM settings.
- Key symbols: `perfetto_protos_ProtoVmConfig.memory_limit_kb`.
- Dependencies/integration: referenced from `DataSourceConfig.protovm_config`.
- Risks/study notes: only one knob is exposed in this visible subset.

## `sources/perfetto/include/perfetto/public/protos/config/trace_config.pzc.h`
- Purpose: generated `TraceConfig` schema plus many nested config messages/enums for session setup.
- Key symbols: top-level `TraceConfig` fields for buffers, data sources, duration, flushing, output, triggers, filtering, priority, notes; nested enums such as `LockdownModeOperation`, `CompressionType`, `WriteFlushMode`, `TriggerMode`, `FillPolicy`; nested messages for triggers, filters, buffers, producers, built-in data sources, etc.
- Dependencies/integration: drives tracing-session setup and public producer/service interoperability; reuses `BuiltinClock`, `SemanticType`, and `DataSourceConfig`.
- Risks/study notes: field numbers and enum values are wire-contract critical; string-filter subsystem is modeled directly in config, useful to study if investigating trace redaction or trigger behavior.

## `sources/perfetto/include/perfetto/public/protos/config/track_event/track_event_config.pzc.h`
- Purpose: generated config message for track-event category/tag filtering and timestamp behavior.
- Key symbols: repeated string-style fields for enabled/disabled categories and tags, booleans for incremental timestamps/debug filtering/dynamic names, `timestamp_unit_multiplier`, thread-time sampling settings.
- Dependencies/integration: likely consumed by track-event data source implementation when enabling categories and timestamp policy.
- Risks/study notes: category/tag fields are declared as repeated STRING via repeated setter semantics from macros, not explicit container types in C.

## `sources/perfetto/include/perfetto/public/protos/trace/clock_snapshot.pzc.h`
- Purpose: generated trace payload definitions for clock snapshots.
- Key symbols: `perfetto_protos_ClockSnapshot`, nested `Clock`, nested enum `BuiltinClocks`, fields `clock_id`, `timestamp`, `is_incremental`, `unit_multiplier_ns`, `primary_trace_clock`.
- Dependencies/integration: referenced from trace packets elsewhere; ties trace timestamps to explicit clock domains.
- Risks/study notes: contains both generic `clock_id` and built-in-clock enum usages, so readers need to handle named and numeric clock identity.

## `sources/perfetto/include/perfetto/public/protos/trace/interned_data/interned_data.pzc.h`
- Purpose: generated schema for the `InternedData` packet payload and selected internable record types.
- Key symbols: `perfetto_protos_InternedData` with many repeated submessage fields (`event_categories`, `event_names`, `debug_annotation_names`, `source_locations`, V8 interned entities, GPU descriptors, strings, etc.); simple `AndroidJobName` message shown fully.
- Dependencies/integration: central to track-event low-level/high-level interning APIs and repeated emission of stable IDs instead of duplicated strings/messages.
- Risks/study notes: most referenced message types are only forward-declared in this file; understanding specific interning payloads requires their separate generated headers, not present here.

## `sources/perfetto/include/perfetto/public/protos/trace/test_event.pzc.h`
- Purpose: generated test schema used to exercise general serialization, nesting, repeated fields, debug annotations, and ProtoVM patch/incremental-state behavior.
- Key symbols: `TestEvent`, nested `ProtoVmIncrementalState`, `ProtoVmPatch`, `ProtoVmMessage`, `ProtoVmSubmessage`, `TestPayload`; fields cover scalars, repeated ints, nested messages, delete lists, and debug annotations.
- Dependencies/integration: useful schema for tests/utilities around public protobuf writing and ProtoVM patch semantics.
- Risks/study notes: visible field layout shows intended merge/delete patterns for ProtoVM-related testing; repeated ints are non-packed here because declared as `VARINT` repeated field entries.

## `sources/perfetto/include/perfetto/public/protos/trace/trace.pzc.h`
- Purpose: generated top-level `Trace` container schema.
- Key symbols: `perfetto_protos_Trace.packet` repeated message field of type `TracePacket`.
- Dependencies/integration: canonical top-level public trace wrapper around repeated packets.
- Risks/study notes: intentionally minimal; actual payload richness lives in `TracePacket`, not shown in this subset.
