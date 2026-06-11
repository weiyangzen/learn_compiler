## `sources/perfetto/src/protozero/filtering/string_filter_unittest.cc`
Purpose: behavior spec for `StringFilter`, especially regex-driven redaction and atrace-specific policies. Important coverage: `kMatchRedactGroups`, `kAtraceMatchRedactGroups`, `kMatchBreak`, `kAtraceMatchBreak`, `kAtraceRepeatedSearchRedactGroups`, semantic-type masks via `SemanticTypeMask::FromWords`, and rule replacement by name. Integration/risk notes: tests show in-place mutation through `MaybeFilter(char*, size_t, semantic_type)`, validate non-UTF / serialized protobuf payloads are left untouched, and expose semantic-type edge cases up to 127 plus a “safe default” for `>=128`; comments around default semantic mask behavior are internally inconsistent, so actual implementation should be cross-checked before relying on test comments alone.

## `sources/perfetto/src/protozero/gen_field_helpers.cc`
Purpose: out-of-line helpers and explicit template instantiations used by generated `.gen.cc` code. Important symbols: `DeserializeString`, `SerializeTinyVarInt`, `SerializeString`, `SerializeUnknownFields`, `MessageSerializer`, and explicit instantiations for packed repeated varint decoding, fixed/extended varint serialization, and `EqualsField<std::string>`. Integration role: this is the linker anchor for code emitted by `cppgen_plugin`; missing instantiations here would surface as link errors rather than compile errors.

## `sources/perfetto/src/protozero/message.cc`
Purpose: core proto writer implementation for `protozero::Message`, including bytes/string append, nested message creation, and finalization. Important logic: `Reset` requires `Message` to stay trivially constructible/destructible; `AppendBytes`/`AppendScatteredBytes` auto-finalize open nested messages; `Finalize` backfills the reserved length field and can compact a 4-byte reserved size down to 1 byte when the nested message stayed in one chunk. Dependencies/integration: relies on `ScatteredStreamWriter`, `MessageArena`, `proto_utils`, and `MessageHandle`; big-endian builds are explicitly unsupported, and correctness depends on callers following the nested-message discipline because only one active child is tracked at a time.

## `sources/perfetto/src/protozero/message_arena.cc`
Purpose: allocation pool for `Message` objects, optimized for nested-message lifetimes. Important symbols: `MessageArena::NewMessage`, `DeleteLastMessageInternal`, `Block::kCapacity`, ASAN poison/unpoison, and `blocks_` front insertion/removal. Integration/risk notes: allocation is placement-new into arena storage and deallocation is strict LIFO without running destructors, so this code depends on `Message` remaining trivially destructible and on callers deleting in reverse allocation order.

## `sources/perfetto/src/protozero/message_arena_unittest.cc`
Purpose: sanity checks for `MessageArena` allocation and reverse-order deletion. Coverage: basic allocate/free/reuse flow and a multi-message case intended to cross block boundaries without direct access to private `kCapacity`. Study note: this validates stack discipline, not serialization behavior.

## `sources/perfetto/src/protozero/message_handle_unittest.cc`
Purpose: regression test for `MessageHandle` move-assignment semantics. Important behavior: reassigning a handle to the same underlying `RootMessage<Message>` must not finalize it as a side effect. Integration role: protects RAII-finalization behavior in common handle move paths.

## `sources/perfetto/src/protozero/message_unittest.cc`
Purpose: broad serialization test suite for `Message`, nested messages, handles, compaction, and scattered writes. Important coverage: primitive encoding, nested message sizes, `AppendScatteredBytes`, side-effect finalization of open children, deep recursion stress, `MessageHandle` finalization/move semantics, and compact vs non-compact size-field backpatching. Risks/study notes: hash-based deep tests are good regression sentinels but opaque for debugging; several tests rely on internal size-field layout and chunk geometry, so refactors to packing/finalization are likely to break them.

## `sources/perfetto/src/protozero/multifile_error_collector.cc`
Purpose: protobuf importer error collector implementation that logs compiler/import errors via `PERFETTO_ELOG`. Important logic: API split on `GOOGLE_PROTOBUF_VERSION >= 4022000`, using `RecordError`/`RecordWarning` for newer protobuf and `AddError`/`AddWarning` for older versions. Integration/risk notes: this is logging-only, with no accumulation or structured reporting, so callers cannot inspect collected diagnostics beyond emitted logs.

## `sources/perfetto/src/protozero/multifile_error_collector.h`
Purpose: declaration of `MultiFileErrorCollectorImpl`, a thin adapter over `google::protobuf::compiler::MultiFileErrorCollector`. Important configuration: protobuf-version-dependent virtual override set, plus `<string_view>` use for new protobuf APIs. Integration role: compatibility shim for protoc/importer code across protobuf releases.

## `sources/perfetto/src/protozero/packed_repeated_fields.cc`
Purpose: storage management for packed repeated field builders. Important logic: `PackedBufferBase::GrowSlowpath` grows 2x below 64 KiB, then 1.5x, aligning allocations to 4096 bytes; `Reset` drops heap storage and reverts to on-stack storage. Integration/risk notes: performance depends on the stack-buffer fast path; large packed fields incur realloc/copy cost.

## `sources/perfetto/src/protozero/proto_decoder.cc`
Purpose: low-level protobuf field parser plus typed-decoder field table population. Important symbols: internal `ParseOneField`, `ProtoDecoder::ReadField`/`FindField`, `TypedProtoDecoderBase::ParseAllFields`, and `ExpandHeapStorage`. Integration notes: invalid wire data aborts parsing gracefully, too-large field IDs or payloads are skipped, repeated fields keep the last occurrence in the direct slot while earlier occurrences are appended to repeated storage for ordered iteration; big-endian is unsupported, and typed decoders intentionally ignore fields beyond their compile-time `num_fields_` cap.

## `sources/perfetto/src/protozero/proto_decoder_fuzzer.cc`
Purpose: fuzz entry point for parser robustness. Important behavior: walks raw fields with `ProtoDecoder` and instantiates both tiny and large `TypedProtoDecoder` variants to exercise parse-all-fields logic on arbitrary inputs. Study note: the `volatile` accumulator exists only to keep field reads alive under optimization.

## `sources/perfetto/src/protozero/proto_decoder_unittest.cc`
Purpose: extensive conformance/regression tests for iterator and typed decoders. Important coverage: strings, repeated/non-repeated semantics, packed repeated decoding for varint/fixed32/fixed64, malformed packed payloads, oversized fields, large field IDs, wire-type mismatch behavior, and move safety for inline-storage decoders. Risks/study notes: tests explicitly document protozero-specific behavior that diverges from fully permissive protobuf decoders, especially around packed fields and high field IDs.

## `sources/perfetto/src/protozero/proto_ring_buffer.cc`
Purpose: framed-message reader for a byte stream carrying length-delimited protobuf messages. Important logic: `TryReadProtoMessage` validates wire type, length varint, size limits, and full-message availability; `RingBufferMessageReader::Append` has a zero-copy fast path when one complete message arrives into an empty buffer; otherwise it compacts or grows paged memory in `kGrowBytes` chunks. Integration/risk notes: framing errors become sticky via `failed_`; there is an explicit expectation that callers `ReadMessage()` after each `Append()`, and messages above `kMaxMsgSize` hard-fail the stream.

## `sources/perfetto/src/protozero/proto_ring_buffer_unittest.cc`
Purpose: validates stream framing behavior, including fast path, fragmented/coalesced input, random chunking, framing-error propagation, and subclassing via a fixed-length reader. Important helpers: custom `operator==`/`operator<<` for `ProtoRingBuffer::Message` and `MakeProtoMessage` for synthetic framed payloads. Study note: tests depend on pointer stability of `last_msg_`, hence the manual `reserve()` in larger cases.

## `sources/perfetto/src/protozero/proto_utils_unittest.cc`
Purpose: unit tests for protobuf tag/varint primitives. Important coverage: tag construction for different wire types, zigzag encode/decode, varint encoding across 1–10 bytes, negative signed-varint encoding behavior, fixed 4-byte redundant size varints, parse bounds checks, and rejection of >10-byte varints. Integration role: these tests protect the foundational encoding/decoding rules used by both writer and decoder code.

## `sources/perfetto/src/protozero/protoc_plugin/BUILD.gn`
Purpose: GN definitions for four host-side protoc plugins. Important targets: `protozero_plugin`, `cppgen_plugin`, `protozero_c_plugin`, and `protozero_rust_plugin`; all depend on `default_deps`, `protoc_lib`, and `src/base`. Integration role: build-system entry point for code generation producing `.pbzero.h`, `.gen.{h,cc}`, `.pzc.h`, and `.pz.rs`.

## `sources/perfetto/src/protozero/protoc_plugin/cppgen_plugin.cc`
Purpose: protoc plugin generating standalone C++ object wrappers (`.gen.h/.gen.cc`) that can parse, mutate, serialize, and preserve unknown fields. Important symbols: `CppObjGenerator`, `GetCppType`, `GetProtozeroSetter`, packed-buffer helpers, enum/class generation, `ParseFromArray`, `Serialize`, `_has_field_` bitset, lazy-field raw storage, and unknown-field passthrough. Risks/integration: rejects explicit proto defaults, groups, and lazy non-message/repeated fields; packed zigzag fields are hard-failed; generated bitset size scales with max field number; generator stores option state in `mutable` members inside a `const Generate`, which is fine for protobuf’s normal single-call flow but not obviously thread-safe if reused concurrently.

## `sources/perfetto/src/protozero/protoc_plugin/protozero_c_plugin.cc`
Purpose: protoc plugin generating macro-based C API descriptors (`.pzc.h`) for the shared-library/public C surface. Important configuration: path/header-guard rewriting options, `invoker`, deterministic descriptor ordering via custom comparators, and separate handling for packed, primitive, message, and extension fields using `PERFETTO_PB_*` macros. Risks/integration: weak imports and groups are unsupported, guard/path prefix mismatches are fatal, extensions are grouped by wrapper message name rather than native protoc grouping, and `private_imports_` are collected for validation context but not emitted.

## `sources/perfetto/src/protozero/protoc_plugin/protozero_plugin.cc`
Purpose: main protozero C++ plugin generating writer classes and typed decoders in `.pbzero.h` plus an intentionally empty `.pbzero.cc`. Important symbols: `kMaxDecoderFieldId = 999`, writer field accessors, nested-message builders, generated decoder class with packed/repeated helpers, field metadata aliases, enum-to-string helpers, and extension wrappers deriving from the extendee message. Risks/integration: decoder accessors are omitted for field IDs above 999, so schemas with very large IDs remain writable but not strongly decodable through generated accessors; sdk mode changes includes; groups/weak imports are unsupported.

## `sources/perfetto/src/protozero/protoc_plugin/protozero_rust_plugin.cc`
Purpose: protoc plugin generating Rust macro invocations (`.pz.rs`) for enums, messages, and extensions. Important configuration: `wrapper_namespace`, `path_strip_prefix`, `invoker`, `external_crate`, and `local_files`; generation uses `pb_enum!`, `pb_msg!`, and `pb_msg_ext!`, with formatting heuristics for short vs multiline enums. Risks/integration: weak imports and groups are unsupported, imports can switch between `crate::` and an external crate based on `local_files`, and `path_add_prefix_` is parsed but unused in visible code, which looks like an incomplete option path.

## `sources/perfetto/src/protozero/scattered_heap_buffer.cc`
Purpose: heap-backed chunk provider for scattered proto writing, with slice reuse and stitching utilities. Important symbols: `Slice`, `GetNewBuffer`, `GetSlices`, `StitchSlices`, `StitchAsUniquePtr`, `GetRanges`, `AdjustUsedSizeOfCurrentSlice`, and `Reset` with `cached_slice_` reuse. Integration/risk notes: slice bookkeeping depends on `writer_->bytes_available()` being current when querying slices, and growth doubles slice size up to `maximum_slice_size_`; reset optimizes reuse of the first slice rather than freeing everything.

## `sources/perfetto/src/protozero/scattered_stream_null_delegate.cc`
Purpose: no-op `ScatteredStreamWriter::Delegate` that always hands out the same memory block. Important symbols: `ScatteredStreamWriterNullDelegate`, stored `chunk_`, and `GetNewBuffer`. Integration role: fallback sink for teardown or resource-exhaustion paths where callers should be able to keep writing without null checks; risk is intentional data overwrite, so it is only safe when serialized output is being discarded.
