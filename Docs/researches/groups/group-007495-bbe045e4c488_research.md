## `sources/perfetto/src/protozero/scattered_stream_writer.cc`
Purpose: core scattered-buffer writer implementation that advances across delegate-provided chunks and supports deferred patching/reservations.

- Important symbols: `ScatteredStreamWriter::Delegate::~Delegate`, `Delegate::AnnotatePatch`, `ScatteredStreamWriter::Reset`, `Extend`, `WriteBytesSlowPath`, `ReserveBytes`.
- Dependencies: `perfetto/protozero/scattered_stream_writer.h`, `perfetto/base/logging.h`, `std::min`; relies on `Delegate::GetNewBuffer()` and `ContiguousMemoryRange`.
- Integration role: low-level sink used by protozero encoders and shlib stream-writer ABI glue; `Reset` accumulates `written_previously_`, `Extend` swaps to a fresh chunk, slow path handles cross-chunk copies, `ReserveBytes` supports later in-place patching.
- Risks: `ReserveBytes` assumes requested size fits in a single fresh buffer; failure is DCHECK-only here. The debug-only `memset` is ABI-compat baggage for older services, so behavior differs by build mode. Chunk lifetime/pinning is delegated externally.
- Study notes: patching semantics are intentionally abstracted through `AnnotatePatch`; comments point at `TraceWriterImpl` as the special delegate that may relocate chunks.

## `sources/perfetto/src/protozero/scattered_stream_writer_unittest.cc`
Purpose: validates chunk extension, reservation, reset, and rewind behavior of `ScatteredStreamWriter`.

- Important coverage: `ScatteredWrites` checks byte-by-byte writes, `ReserveBytes`, `ReserveBytesUnsafe`, multi-chunk copying, and final serialized chunk contents; `Rewind` checks moving previously written bytes backward within the current range.
- Dependencies: `FakeScatteredBuffer`, `gtest/gmock`, `memcpy`, logging headers.
- Integration role: acts as executable spec for chunk accounting (`bytes_available`, chunk count) and visible wire layout after reserved writes are backfilled.
- Risks: tests codify exact chunk hex layouts and chunk size assumptions (`kChunkSize = 8`), so implementation refactors that preserve semantics but alter layout strategy may need coordinated updates.
- Study notes: the test demonstrates that `ReserveBytes` may force a new chunk even when the current chunk is not yet exhausted, and that writing into reserved memory must not affect `bytes_available()`.

## `sources/perfetto/src/protozero/static_buffer.cc`
Purpose: delegate for one-shot fixed-capacity writing.

- Important symbols: `StaticBufferDelegate::~StaticBufferDelegate`, `StaticBufferDelegate::GetNewBuffer`.
- Dependencies: `perfetto/protozero/static_buffer.h`, `perfetto/base/logging.h`.
- Integration role: feeds a single preallocated `ContiguousMemoryRange` to stream writers; intended for callers that already know the upper bound.
- Risks: second growth attempt is fatal via `PERFETTO_FATAL("Static buffer too small")`; estimate mistakes become process-terminating, not recoverable errors.
- Study notes: internal `get_new_buffer_called_once_` is the only enforcement visible here.

## `sources/perfetto/src/protozero/test/cppgen_conformance_unittest.cc`
Purpose: conformance suite for the generated C++ proto API against official protobuf-generated classes.

- Important symbols/helpers: templated `SetTestingFields`, `CheckTestingFields`; tests for encode/decode symmetry, nested messages, unknown-field preservation, default-presence semantics, packed repeated fields, and multi-package references.
- Dependencies: protozero generated `.gen.h` headers, official protobuf `.pb.h` headers, `message_handle.h`, `packed_repeated_fields.h`, gtest/gmock.
- Integration role: verifies the cppgen compiler emits ABI- and wire-compatible classes for scalar fields, enums, nesting, lazy/raw payloads, and package-qualified types.
- Risks: preservation tests rely on exact versioning behavior and enum numeric stability; if unknown-field retention or lazy-field handling changes, these tests should fail quickly.
- Study notes: this file is especially useful for understanding supported schema features in cppgen: negative enums, packed fields, unknown field passthrough, and cross-package symbol naming.

## `sources/perfetto/src/protozero/test/example_proto/extensions.proto`
Purpose: schema fixture for extension and wire-compatibility tests.

- Important symbols: `RealFakeEvent` with `extensions 10 to 99`, payload messages `SystemA`/`SystemB`, extension holder `BrowserExtension`, compatibility mirror `LegacyFakeEvent`.
- Dependencies: proto2 syntax and extension support.
- Integration role: drives tests that validate protozero’s extension encoding and compatibility between split extension-based layouts and legacy inline fields.
- Risks: extensions are proto2-only and depend on field-number stability (`10`, `11`); any renumbering breaks compatibility guarantees under test.
- Study notes: `BrowserExtension` exists mainly for naming; the actual extended wire target is `RealFakeEvent`.

## `sources/perfetto/src/protozero/test/example_proto/library.proto`
Purpose: import/public-import fixture and shared message definition.

- Important symbols: `TransgalacticMessage`, nested enum `MessageType`, public import of `library_internals/galaxies.proto`.
- Dependencies: `Galaxy` enum from a publicly imported proto.
- Integration role: tests whether generated headers propagate public imports correctly and whether nested enum references survive across files.
- Risks: public-import chains are build-generator sensitive; broken include generation would surface in downstream compilation/tests.
- Study notes: no fields actually use `TrickyPublicImport`, but the import chain reaches it via `galaxies.proto`.

## `sources/perfetto/src/protozero/test/example_proto/library_internals/galaxies.proto`
Purpose: defines a shared enum and extends the public-import chain.

- Important symbols: enum `Galaxy` with values `MILKY_WAY`, `ANDROMEDA`, `SUNFLOWER`; public import of `upper_import.proto`.
- Dependencies: proto2, `upper_import.proto`.
- Integration role: intermediate public-import hop used by `library.proto` and related conformance tests.
- Risks: enum numeric values are part of wire format; public import resolution must preserve visibility.
- Study notes: useful when tracing why `library.pbzero.h` is expected to expose types from `upper_import.proto`.

## `sources/perfetto/src/protozero/test/example_proto/other_package/test_messages.proto`
Purpose: cross-package schema fixture in a non-`protozero.test.protos` namespace.

- Important symbols: package `other_package`, top-level enum `Enum`, message `Message`, nested message `NestedMessage`, nested enum `NestedEnum`.
- Dependencies: proto2 only.
- Integration role: exercises fully qualified type references and generated naming for foreign packages in both cppgen and protozero tests.
- Risks: package name collisions or generator namespace bugs would show up here.
- Study notes: enum values intentionally differ from the subpackage variant, so tests can detect wrong package resolution.

## `sources/perfetto/src/protozero/test/example_proto/subpackage/test_messages.proto`
Purpose: same structural fixture as the other-package schema, but under a nested protozero package.

- Important symbols: package `protozero.test.protos.subpackage`, `Enum`, `Message`, `Message.NestedMessage`, `Message.NestedEnum`.
- Dependencies: proto2.
- Integration role: validates codegen for nested packages and relative references like `subpackage.Message`.
- Risks: generated symbol spelling differs between protobuf/protozero APIs; tests rely on consistent mapping.
- Study notes: paired with `other_package/test_messages.proto` to check both relative and fully-qualified references.

## `sources/perfetto/src/protozero/test/example_proto/test_messages.proto`
Purpose: master schema fixture covering most supported field kinds and generator edge cases.

- Important symbols: `TransgalacticParcel`; enums `SmallEnum`, `SignedEnum`, `BigEnum`, `VeryNegativeEnum`; messages `EveryField`, `NestedA`, `CamelCaseFields`, `PackedRepeatedFields`, `TestVersioning_V1`, `TestVersioning_V2`, `DifferentPackages`.
- Dependencies: imports `library.proto`, `other_package/test_messages.proto`, `subpackage/test_messages.proto`.
- Integration role: backs nearly all protozero/cppgen conformance and benchmark code; defines field numbering, nested types, lazy fields, packed repeated fields, and package-crossing references.
- Risks: comments explicitly mark unsupported plugin features (`packed sint*`, repeated bool); tests and generators are coupled to those limitations. Versioning messages depend on preserving unknown fields across decode/re-encode.
- Study notes: `CamelCaseFields` is the naming-normalization stress case; `DifferentPackages` shows relative vs absolute package qualification.

## `sources/perfetto/src/protozero/test/example_proto/upper_import.proto`
Purpose: minimal proto used only to test public-import propagation.

- Important symbols: empty message `TrickyPublicImport`.
- Dependencies: proto2.
- Integration role: terminal node of the `library.proto -> galaxies.proto -> upper_import.proto` import chain.
- Risks: none in schema logic; failures here usually indicate codegen/include handling bugs rather than protobuf semantics.
- Study notes: presence of an empty message is enough to validate header visibility.

## `sources/perfetto/src/protozero/test/fake_scattered_buffer.cc`
Purpose: test delegate implementation that allocates fixed-size heap chunks and exposes inspection helpers.

- Important symbols: local `ToHex`, `FakeScatteredBuffer::GetNewBuffer`, `GetChunkAsString`, `GetBytes`, `GetBytesAsString`.
- Dependencies: header counterpart, `gtest` for `ASSERT_LE`, heap allocation via `unique_ptr<uint8_t[]>`, string/stream formatting.
- Integration role: deterministic backing store for `ScatteredStreamWriter` unit tests and any code needing chunk-level introspection.
- Risks: `GetBytes` asserts bounds instead of returning error; test helper assumes chunks never shrink and remain valid for the test lifetime.
- Study notes: `GetNewBuffer` zero-fills chunks, which makes unwritten/reserved bytes visible in hex assertions.

## `sources/perfetto/src/protozero/test/fake_scattered_buffer.h`
Purpose: declaration of the fixed-size chunk test delegate.

- Important symbols: class `FakeScatteredBuffer : public ScatteredStreamWriter::Delegate`, `chunk_size_`, `chunks_`, accessors and byte-dump helpers.
- Dependencies: `perfetto/protozero/scattered_stream_writer.h`, STL containers/strings.
- Integration role: lightweight mockable storage layer for scattered-writer tests.
- Risks: exposes raw chunk ownership vector by const reference; callers can inspect but must not assume contiguous global storage.
- Study notes: header comment makes the intended usage explicit: simple fixed-size chunk allocator only.

## `sources/perfetto/src/protozero/test/proto_ring_buffer_benchmark.cc`
Purpose: benchmarks `ProtoRingBuffer` message reading under large refill patterns.

- Important symbols: `BM_ProtoRingBufferReadLargeChunks`, `BM_ProtoRingBufferRead`, `kTestTrace`, `kChunkSize`.
- Dependencies: Google Benchmark, `perfetto::base::ReadFile`, test-data path helper, `perfetto/ext/protozero/proto_ring_buffer.h`.
- Integration role: performance regression harness for streaming protobuf packet extraction from a ring buffer.
- Risks: benchmark validity depends on external trace file availability and realistic packet distribution; one benchmark appends the whole trace on depletion, the other cycles through 3 MiB appends.
- Study notes: both loops treat `ReadMessage().valid()` as the producer/consumer boundary and exclude append cost from timed sections.

## `sources/perfetto/src/protozero/test/protozero_benchmark.cc`
Purpose: compares serialization throughput of libprotobuf, protozero, and a “speed-of-light” raw serializer.

- Important symbols: `SOLMsg`, `FillMessage_Simple`, `FillMessage_Nested`, `Clobber`, six `BM_Protozero_*` benchmarks, global 64 MiB cyclic buffer.
- Dependencies: Google Benchmark, `perfetto/protozero/static_buffer.h`, generated `pbzero` and official protobuf headers, `PERFETTO_ALWAYS_INLINE`, `unistd.h`.
- Integration role: quantifies serialization overhead and motivates protozero design tradeoffs.
- Risks: `SOLMsg` is intentionally unrealistic and unsafe outside benchmarking; `kBufPerIteration` must exceed actual write size. Results depend on CPU/memory behavior, and `Clobber` is explicitly compensating for out-of-order-store artifacts.
- Study notes: `StaticBuffered<pbzero::EveryField>` is the protozero baseline; nested benchmark includes recursive child emission to depth 3.

## `sources/perfetto/src/protozero/test/protozero_conformance_unittest.cc`
Purpose: main protozero wire-conformance suite against official protobuf decoding.

- Important symbols/tests: scalar field encoding, nested messages, extensions, legacy wire compatibility, public imports, generated field-number constants, packed repeated encodings, resize behavior, enum-to-string helpers, different-package references.
- Dependencies: `message_handle.h`, `packed_repeated_fields.h`, `scattered_heap_buffer.h`, generated `.pbzero.h` and golden `.pb.h` headers, gtest/gmock.
- Integration role: validates protozero writer/decoder/codegen behavior across many schema shapes and low-level encoding helpers such as `PackedVarInt` and `PackedFixedSizeInt`.
- Risks: tests rely on exact serialized sizes and tags, so they double as ABI/wire-format guards. Comments note current plugin limitations and flag historical regression targets.
- Study notes: `ExtensionsWireCompatibility` is especially informative because it decodes extension payloads via raw field lookup, not only high-level APIs.

## `sources/perfetto/src/protozero/text_to_proto/BUILD.gn`
Purpose: GN target for the text-to-proto conversion utility.

- Important configuration: `source_set("text_to_proto")` with sources `text_to_proto.cc` and `.h`.
- Dependencies: local `..:protozero`, `../../base`, generated descriptors from `../../../protos/perfetto/common:cpp`, and shared `default_deps`.
- Integration role: packages the parser/converter as a reusable library within Perfetto.
- Risks: descriptor support is hard-wired to generated common descriptor protos in deps; consumers must link matching protozero/base pieces.
- Study notes: no tests/benchmarks are declared here in the visible subset.

## `sources/perfetto/src/protozero/text_to_proto/text_to_proto.cc`
Purpose: parses a restricted textproto-like syntax into binary protobuf using a `FileDescriptorSet` and raw protozero message emission.

- Important symbols: lexer/parser state enum `ParseState`, `Token`, `ParserDelegateContext`, `ErrorReporter`, `ParserDelegate`, top-level `Parse`, `AddNestedDescriptors`, and exported `TextToProto`.
- Dependencies: protozero `Message`/`HeapBuffered`, descriptor protos from `descriptor.gen.h`, Perfetto status and string utilities, STL containers, C stdlib/stdio.
- Integration role: descriptor-driven bridge from textual config/input to serialized proto bytes; walks descriptors/maps by fully qualified type name, emits fields via low-level `Append*` APIs.
- Risks: numeric parsing is limited. `ParseInteger` uses `sscanf(..., "%" PRIu64)` into unsigned storage, so negative numeric literals accepted lexically may not be robustly handled for integer fields. String escaping supports C-style escapes and strict 3-digit octal only; invalid input becomes formatted errors. Field lookup is linear per message. Duplicate non-repeated fields are rejected.
- Study notes: grammar is intentionally simple: comments start with `#`, strings are double-quoted only, nesting uses `{}` with optional `:` before values, and only bool/enum identifiers are supported as bare words. `FieldToTypeName` and error formatting make the parser user-facing.

## `sources/perfetto/src/protozero/text_to_proto/text_to_proto.h`
Purpose: public declaration for descriptor-based text-to-binary proto conversion.

- Important symbol: `protozero::TextToProto(...) -> StatusOr<std::vector<uint8_t>>`.
- Dependencies: `perfetto/ext/base/status_or.h`, basic STL/string headers.
- Integration role: stable entry point for callers supplying a serialized `FileDescriptorSet`, root message type name, and text input.
- Risks: header comment says “converts `input` from binary proto to textproto,” but function name/signature and implementation do the opposite; this is documentation drift.
- Study notes: `file_name` is only for diagnostics, not filesystem access.

## `sources/perfetto/src/protozero/virtual_destructors.cc`
Purpose: out-of-line virtual destructor definitions for ABI/link stability.

- Important symbols: `CppMessageObj::~CppMessageObj`, `MessageFinalizationListener::~MessageFinalizationListener`.
- Dependencies: `cpp_message_obj.h`, `message_handle.h`.
- Integration role: provides translation-unit definitions required by virtual classes declared in headers, avoiding weak ODR/linker issues.
- Risks: minimal logic, but removing these definitions could break linkage for users of the virtual interfaces.
- Study notes: this file exists solely for vtable/destructor emission.

## `sources/perfetto/src/shared_lib/BUILD.gn`
Purpose: build graph for the C shared-library-facing Perfetto implementation.

- Important configuration: `source_set("for_testing")`, `source_set("shared_lib")`, `shared_library("libperfetto_c")`, optional `static_library("libperfetto_c_headers")`.
- Dependencies: public headers, protozero includes, tracing client API, `track_event`, `base`, `default_deps`; conditional `assert_no_deps` against Abseil in some builds.
- Integration role: separates implementation, test-only reset helpers, and exported C shared library packaging.
- Risks: `PERFETTO_SHLIB_SDK_IMPLEMENTATION` must be consistent across compilation units. The empty-header-only static library is generator-only because Windows `lld-link` rejects empty archives.
- Study notes: this is the main ABI assembly point for the shared library subset.

## `sources/perfetto/src/shared_lib/data_source.cc`
Purpose: C ABI bridge for registering and driving shared-library data sources on top of Perfetto’s C++ tracing internals.

- Important symbols: opaque `PerfettoDsImpl`, async stop helper `PerfettoDsAsyncStopper`, `ShlibDataSource`, TLS helpers (`CreateShlibTls`, `CreateShlibIncrementalState`, `ClearShlibIncrementalState`), exported `PerfettoDs*` functions, thread-local `g_tls_cache`.
- Dependencies: public ABI headers (`data_source_abi.h`, `stream_writer_abi.h`, atomic ABI), protozero stream writer, tracing internals (`DataSourceType`, `TracingTLS`, `TracingMuxer`), `reset_for_testing.h`, `src/shared_lib/stream_writer.h`.
- Integration role: owns registration-time callback wiring, instance lifecycle forwarding, TLS/incremental-state construction, enabled-instance bookkeeping, trace iteration fast path, packet begin/end, and flush/stop async completion.
- Risks: lifetime and locking are subtle. `PerfettoDsImplGetInstanceLocked`/`ReleaseInstanceLocked` depend on internal-state lock discipline even across stop races. `enabled` is shared via atomic pointer to C callers; consistency depends on `enabled_instances` bitset + mutex. Data sources cannot be unregistered normally, so destruction is test-only. Callback combinations determine whether incremental state is created/cleared.
- Study notes: `PerfettoDsImplRegister` transfers ownership of `ds_impl` only on success. Trace iteration uses cached TLS per data source index and explicit `TracePrologue`/`TraceEpilogue`, which is the core fast-path mechanism exposed to macros.

## `sources/perfetto/src/shared_lib/heap_buffer.cc`
Purpose: shared-library heap buffer ABI for constructing/copying/destroying scattered protozero output buffers.

- Important symbols: `PerfettoHeapBufferCreate`, `PerfettoHeapBufferCopyInto`, `PerfettoHeapBufferDestroy`.
- Dependencies: public `heap_buffer.h`, `protozero::ScatteredHeapBuffer`, shared-lib `stream_writer.h`.
- Integration role: gives C API users a self-owned serialization buffer plus a `PerfettoStreamWriter` view suitable for generated C proto emitters.
- Risks: caller must keep `PerfettoStreamWriter.write_ptr` in sync; functions explicitly push `w->write_ptr` back into the underlying `ScatteredStreamWriter` before copying/destroying. Fixed initial/growth sizes are hardcoded to `4096`.
- Study notes: copy-out walks `ScatteredHeapBuffer::GetSlices()` and only copies each slice’s used range.

## `sources/perfetto/src/shared_lib/pb_decoder.cc`
Purpose: low-level C ABI protobuf field iterator/skipper.

- Important symbols: `PerfettoPbDecoderParseField`, `PerfettoPbDecoderSkipField`, helper `Uint64RepresentableIn`.
- Dependencies: `perfetto/public/abi/pb_decoder_abi.h`, `perfetto/public/pb_utils.h`, `protozero/proto_utils.h`.
- Integration role: parses protobuf wire format without schema knowledge for the public C API and tests.
- Risks: only supports varint, length-delimited, fixed32, and fixed64 wire types; unsupported/invalid tags yield `ERROR`. Bounds checks are explicit and defensive, but callers must stop on error. Delimited lengths must fit `size_t`.
- Study notes: fixed-width parsing is manually little-endian; the code never allocates and advances `decoder->read_ptr` in place.

## `sources/perfetto/src/shared_lib/producer.cc`
Purpose: shared-library producer-side initialization and trigger activation wrappers.

- Important symbols: `perfetto::shlib::ResetForTesting`, `PerfettoProducerBackendInitArgs{Create,SetShmemSizeHintKb,Destroy}`, `PerfettoProducerInProcessInit`, `PerfettoProducerSystemInit`, `PerfettoProducerActivateTriggers`.
- Dependencies: producer ABI header, `perfetto::Tracing`, backend type constants, internal `TracingMuxerImpl`, test reset helpers.
- Integration role: exposes simple C entry points for initializing tracing backends and raising triggers, plus a test-only reset hook that also clears shlib TLS caches.
- Risks: `ResetForTesting` assumes no active tracing operations; misuse outside controlled tests could race with internal global state. Trigger list parsing expects a null-terminated array.
- Study notes: backend init only sets `backends` and `shmem_size_hint_kb` from visible code.

## `sources/perfetto/src/shared_lib/reset_for_testing.h`
Purpose: declarations for shared-library test-only reset/destruction hooks.

- Important symbols: `ResetDataSourceTls`, `ResetTrackEventTls`, `DsImplDestroy`, `ResetForTesting`.
- Dependencies: `perfetto/public/abi/data_source_abi.h`.
- Integration role: allows tests to clean global/TLS state and tear down registered data-source implementations after `Tracing::ResetForTesting`.
- Risks: comments explicitly constrain use to testing scenarios with no concurrent tracing.
- Study notes: this header is exposed through the `for_testing` GN target, not normal public API.

## `sources/perfetto/src/shared_lib/stream_writer.cc`
Purpose: ABI glue between `PerfettoStreamWriter` POD state and `protozero::ScatteredStreamWriter`.

- Important symbols: `PerfettoStreamWriterUpdateWritePtr`, `NewChunk`, `AnnotatePatch`, `AppendBytesSlowpath`, `ReserveBytesSlowpath`.
- Dependencies: shared-lib header, protozero `ScatteredStreamWriter`, public stream-writer ABI, `PERFETTO_STREAM_WRITER_PATCH_SIZE`.
- Integration role: backs the public C writer macros/functions with slow-path calls into protozero and mirrors state back into the ABI struct via `UpdateStreamWriter`.
- Risks: correctness depends on always syncing `w->write_ptr` into the C++ writer before invoking slow paths. `AnnotatePatch` zeroes the patch region first and relies on a static-asserted patch-size ABI match.
- Study notes: `NewChunk` calls `Extend()` directly, exposing chunk rollover to C-generated serializers.

## `sources/perfetto/src/shared_lib/stream_writer.h`
Purpose: inline helper for mirroring visible writer state from protozero into the C ABI struct.

- Important symbol: `perfetto::UpdateStreamWriter`.
- Dependencies: public `stream_writer_abi.h`, protozero `scattered_stream_writer.h`.
- Integration role: shared by heap-buffer and data-source paths after any operation that may move the active chunk or write pointer.
- Risks: `written_previously` is cast to `size_t`; very large streams would depend on the ABI type width matching expectations.
- Study notes: only snapshots current range pointers and cumulative bytes; it does not own or validate memory.

## `sources/perfetto/src/shared_lib/test/BUILD.gn`
Purpose: GN targets for shared-library test utilities, benchmarks, and integration tests.

- Important configuration: `source_set("utils")`, optional `source_set("benchmarks")`, optional `source_set("integrationtests")`, all with `PERFETTO_SDK_DISABLE_SHLIB_EXPORT`.
- Dependencies: `..:shared_lib`, public headers, gtest/gmock or benchmark, base, and test proto targets as needed.
- Integration role: isolates shared-lib validation infrastructure from production builds and gates heavier suites behind build flags.
- Risks: coverage depends on `enable_perfetto_benchmarks` and `enable_perfetto_integration_tests`; disabled flags silently omit those suites.
- Study notes: the export-disable define suggests tests link implementation directly rather than through symbol export mechanics.

## `sources/perfetto/src/shared_lib/test/api_integrationtest.cc`
Purpose: comprehensive integration test suite for the shared-library C API, covering protobuf decoding, serialization helpers, data-source lifecycle, async stop/flush, TLS/incremental state, trigger activation, and track-event macros.

- Important symbols: global test data sources (`data_source_1`, `data_source_2`, `data_source_protovm`), `MockDs2Callbacks`, fixtures `SharedLibProtozeroSerializationTest`, `SharedLibDataSourceTest`, `SharedLibProducerTest`, `SharedLibTrackEventTest`, and numerous matcher-heavy tests.
- Dependencies: large public ABI surface (`producer`, `data_source`, `heap_buffer`, `pb_decoder`, `tracing_session`, `track_event`, generated `.pzc.h` schemas), shared-lib test utils, gtest/gmock, `reset_for_testing.h`.
- Integration role: executable end-to-end validation that the C ABI can serialize protos, register data sources, trace packets, manage async lifecycle, expose custom TLS/incremental state, emit ProtoVM metadata, activate triggers, and use both high-level and low-level track-event APIs.
- Risks: many tests encode assumptions about internal muxer timing and stop-state races, especially `GetInstanceLockedStopBeforeRelease` and incremental-state-clear tests gated by `PERFETTO_FLAGS_TRACK_EVENT_INCREMENTAL_STATE_CLEAR_NOT_DESTROY`. Failures may indicate either ABI regressions or internal scheduling changes.
- Study notes: this is the best visible map of the shlib API surface. It shows how generated C proto writers are used, how `PerfettoPbDecoder` is intended to be iterated, how category enablement is cached, and how track-event interned data is expected to appear on the wire.
