## `sources/perfetto/src/protovm/compiler/instruction_emitter.cc`
- Purpose: lowers higher-level compiler intents into `VmInstruction` trees by appending `select`, `set`, `merge`, `del`, and register-load patterns into a `VmProgram`.
- Key symbols: `InstructionEmitter::Scope` abstracts “current instruction/program + src/dst proto descriptors”; `Select` and `SelectByKey` emit cursor navigation; `MergeByKey`/`DeleteByKey` use fixed `REGISTER_ID = 0` to bridge src key reads into dst map-style selection.
- Dependencies/integration: depends on `DescriptorPool` / `ProtoDescriptor` lookup from trace processor metadata and on `vm_program.pbzero` encoding; recursive `Merge(..., is_recursive=true)` walks message descriptors and skips deprecated/repeated submessages.
- Risks/study notes: recursive merge assumes `dst.src_proto == dst.dst_proto` and crashes on mismatch via `PERFETTO_CHECK`; map selection is modeled as a path component with `map_key_field_id` instead of a normal field id; missing field/type descriptors are recoverable `ErrStatus`, but malformed scope state is treated as fatal.

## `sources/perfetto/src/protovm/compiler/instruction_emitter.h`
- Purpose: public interface for the ProtoVM compiler backend that converts logical compile steps into serialized VM bytecode structure.
- Key symbols: `Scope` carries current output node plus active src/dst schema context; public methods cover navigation (`Select`, `SelectByKey`) and mutation templates (`Set`, `Merge`, `MergeByKey`, `DeleteIfPresent`, `DeleteByKey`); `kDefaultAbortLevel` is `SKIP_CURRENT_INSTRUCTION_AND_BREAK_OUTER`.
- Dependencies/integration: tied to `protos::pbzero::VmInstruction` / `VmProgram` and trace-processor descriptor APIs; consumers need an external `DescriptorPool`.
- Risks/study notes: API exposes raw protobuf builder pointers inside `Scope`, so lifetime is coupled to caller-owned pbzero objects; `Field` encodes both field number and nested message descriptor, which is central to path resolution.

## `sources/perfetto/src/protovm/compiler/main.cc`
- Purpose: CLI entrypoint for the ProtoVM compiler; loads `.proto` schemas, reads a `CompileConfig` textproto from stdin, emits binary `VmProgram` on stdout.
- Key symbols/config: `LoadDescriptors` builds a `FileDescriptorSet` including transitive imports via protobuf `Importer`; command line supports `-I/--proto_path` and positional proto files.
- Dependencies/integration: uses protobuf full runtime/importer, Perfetto file/getopt helpers, `protozero::MultiFileErrorCollectorImpl`, and `perfetto::protovm::Compiler`.
- Risks/study notes: at least one root proto is mandatory; errors are surfaced via stderr and exit code 1; descriptor collection deduplicates by file name only, so path aliasing behavior comes from protobuf importer resolution.

## `sources/perfetto/src/protovm/error_handling.cc`
- Purpose: formats stacktrace entries for ProtoVM abort propagation.
- Key symbols: two `LogStacktraceMessage` overloads, one printf-style and one message-less fallback; both prepend `file:line`.
- Dependencies/integration: writes into `Stacktrace` used by `StatusOr<T>` abort state.
- Risks/study notes: implementation does two-pass `snprintf`/`vsnprintf` sizing; correctness depends on reinitializing `va_list` before the second format pass, which this code does.

## `sources/perfetto/src/protovm/error_handling.h`
- Purpose: defines ProtoVM-local status model and macros for structured error/abort propagation with stacktraces.
- Key symbols: `Status` (`kOk`, `kError`, `kAbort`), `StatusOr<T>` with inline storage or `unique_ptr<Stacktrace>`, and macros `PROTOVM_ABORT`, `PROTOVM_RETURN`, `PROTOVM_RETURN_IF_NOT_OK`, `PROTOVM_ASSIGN_OR_RETURN`.
- Dependencies/integration: layered on Perfetto logging/compiler annotations, but intentionally separate from generic `base::StatusOr`; used throughout parser/executor/cursor code to distinguish recoverable errors from VM-program aborts.
- Risks/study notes: move-only, no copy semantics; abort stacktrace is only allocated for `kAbort`; implicit constructors are deliberate for ergonomic returns but widen conversion surface, especially `StatusOr<U> -> StatusOr<void>`.

## `sources/perfetto/src/protovm/executor.cc`
- Purpose: concrete execution primitives that parser delegates to for cursor movement, register IO, and data mutations.
- Key symbols: `EnterField`, `EnterRepeatedFieldAt`, `EnterRepeatedFieldByKey`, `ReadRegister`, `WriteRegister`, `Delete`, `Merge`, `Set`; registers are 32 optional `uint64_t` slots.
- Dependencies/integration: bridges `Parser` with `RoCursor` and `RwProto::Cursor`; dst navigation honors `create_if_not_exist`, src never does for mapped repeated fields.
- Risks/study notes: mapped repeated-field lookup is explicitly unsupported on src; register misuse is an abort, not a normal error; `Merge` insists src is bytes and `Set` accepts either scalar or bytes, matching VM op semantics.

## `sources/perfetto/src/protovm/executor.h`
- Purpose: declares VM runtime cursor bundle plus a virtual executor seam for unit testing parser flow independently from data structures.
- Key symbols: `Cursors` contains src, dst, selected cursor enum, `create_if_not_exist`, and `innermost_saved_dst` alias-tracking pointer; `Executor` methods are virtual.
- Dependencies/integration: depends on `error_handling`, `ro_cursor`, `rw_proto`, and generated cursor enum from `vm_program.pbzero`.
- Risks/study notes: `innermost_saved_dst` is parser-facing state used to prevent deletion of aliased dst cursors; only 32 registers exist because `registers_` is fixed-size.

## `sources/perfetto/src/protovm/node.cc`
- Purpose: small utility translating the active `Node::value` variant alternative into a human-readable type name.
- Key symbols: `Node::GetTypeName()` uses `std::visit` across `Bytes`, `Empty`, repeated-field wrappers, `Message`, and `Scalar`.
- Dependencies/integration: used in abort diagnostics in `RwProtoCursor`.
- Risks/study notes: if variant alternatives change, this switch must be kept in sync or it falls back to `"<unknown>"`.

## `sources/perfetto/src/protovm/node.h`
- Purpose: defines the schema-agnostic in-memory tree used by `RwProto`.
- Key symbols: `Node` variant alternatives (`Bytes`, `Empty`, `IndexedRepeatedField`, `MappedRepeatedField`, `Message`, `Scalar`); `MapNode` + `IntrusiveMap` model keyed ownership via intrusive trees; `has_been_merged` tracks merge semantics.
- Dependencies/integration: built on `OwnedPtr`, `Scalar`, and `base::IntrusiveTree`; forms the storage contract for allocator/cursor/serializer code.
- Risks/study notes: repeated fields are modeled as structural nodes keyed either by index or by logical map key, not both simultaneously; `Bytes` stores untyped payload plus size, so schema meaning is deferred to traversal logic.

## `sources/perfetto/src/protovm/owned_ptr.h`
- Purpose: ownership marker for allocator-managed objects that should not self-delete.
- Key symbols: move-only `OwnedPtr<T>` with `release`, `reset`, dereference, and pointer accessors; destructor calls `reset()`.
- Dependencies/integration: heavily used by `RwProto` node graphs and allocator APIs instead of `std::unique_ptr`.
- Risks/study notes: `reset()` asserts current pointer is null, so this type cannot replace an existing pointee; deletion must always be performed by the external allocator, otherwise memory leaks are expected by design.

## `sources/perfetto/src/protovm/parser.cc`
- Purpose: interprets a serialized `VmProgram` and drives execution against src/dst cursors.
- Key symbols: `Run`, `ParseInstructions`, `ParseInstruction`, `ParseMerge`, `ParseRegLoad`, `ParseSelect`, `ParseSelectRec`; abort-level handling distinguishes skip-current, break-outer, and abort-whole-program behaviors.
- Dependencies/integration: consumes `vm_program.pbzero` decoders and delegates effects to `Executor`; restores saved cursor frames around `select`.
- Risks/study notes: delete safety is subtle: parser aborts if a `del` would invalidate a dst cursor snapshot held by an enclosing `select`; repeated-field selection supports three path forms: iterate (`is_repeated`), indexed (`array_index` next component), and mapped (`map_key_field_id` + register); empty-path `select` still creates aliasing hazards.

## `sources/perfetto/src/protovm/parser.h`
- Purpose: parser interface for running a program against a patch and mutable state.
- Key symbols: stores decoded `VmProgram`, mutable `Cursors`, and injected `Executor*`; private methods mirror instruction kinds.
- Dependencies/integration: central orchestration point between serialized VM bytecode and runtime cursor operations.
- Risks/study notes: parser is stateful per `Run`; caller must provide fresh src/dst for each execution.

## `sources/perfetto/src/protovm/ro_cursor.cc`
- Purpose: read-only cursor over arbitrary protobuf bytes/fields without schema knowledge.
- Key symbols: `EnterField`, `EnterRepeatedFieldAt`, `IterateRepeatedField`, `IsScalar`, `IsBytes`, `GetScalar`, `GetBytes`; nested `RepeatedFieldIterator` scans decoder fields lazily by id.
- Dependencies/integration: built on `protozero::Field`, `ProtoDecoder`, and Proto wire-type utilities; used as VM src cursor.
- Risks/study notes: repeated-field access is linear scan every time; `EnterRepeatedFieldAt` stores `field.as_bytes()` rather than the raw field object, so child navigation assumes repeated elements are length-delimited messages; wrong wire type is an abort, missing field is a recoverable error.

## `sources/perfetto/src/protovm/ro_cursor.h`
- Purpose: declares read-only protobuf traversal API exposed to parser/executor/tests.
- Key symbols: `data_` is `variant<ConstBytes, Field>`, enabling cursor to point at whole-message bytes or a specific field.
- Dependencies/integration: relies on `error_handling` and `Scalar`.
- Risks/study notes: no schema cache or indexing; all navigation is by field number and wire type only.

## `sources/perfetto/src/protovm/rw_proto.cc`
- Purpose: owns the mutable schema-agnostic proto tree and serializes it back to wire format.
- Key symbols: ctor initializes empty root, dtor asks allocator to recursively release referenced data, `GetRoot` returns cursor, `Serialize` / `SerializeField` emit node tree into `protozero::Message`.
- Dependencies/integration: depends on `Node`, `Allocator`, `RwProtoCursor`, and `protozero::Message`; used as VM incremental state.
- Risks/study notes: serialization preserves intrusive-map iteration order, so repeated-field order depends on index/key ordering in those maps; root may also hold raw bytes and gets appended directly without decomposition.

## `sources/perfetto/src/protovm/rw_proto.h`
- Purpose: documents and declares the mutable protobuf representation used by ProtoVM.
- Key symbols: large design comment describes `Message`, `Empty`, `Bytes`, `Scalar`, `IndexedRepeatedField`, `MappedRepeatedField` roles and memory-management goals.
- Dependencies/integration: exposes only `Cursor`, construction with external `Allocator`, and serialization.
- Risks/study notes: repeated fields and keyed repeated fields are explicit structural node types, which explains later cursor conversion costs and incompatibilities.

## `sources/perfetto/src/protovm/rw_proto_cursor.cc`
- Purpose: mutable cursor implementation for editing the `RwProto` node tree.
- Key symbols: navigation (`HasField`, `EnterField`, `EnterRepeatedFieldAt`, `IterateRepeatedField`, `EnterRepeatedFieldByKey`), mutations (`SetBytes`, `SetScalar`, `Merge`, `Delete`), and many conversion helpers (`ConvertToMessageIfNeeded`, `ConvertToIndexedRepeatedFieldIfNeeded`, `ConvertToMappedRepeatedFieldIfNeeded`).
- Dependencies/integration: uses allocator-backed node creation/deletion, intrusive maps, `protozero::ProtoDecoder`, and ProtoVM status macros; this is the core state-manipulation engine behind executor ops.
- Risks/study notes: many operations repurpose node types in place, so access pattern matters; indexed and mapped repeated-field views are mutually exclusive; merge semantics are nuanced: repeated fields replace prior contents, `kSkipSubmessages` preserves already-materialized submessages, `kDelIfSrcEmpty` deletes empty length-delimited fields, and mapped repeated-field merge is explicitly unsupported.

## `sources/perfetto/src/protovm/rw_proto_cursor.h`
- Purpose: public mutable cursor API over `RwProto`.
- Key symbols: `MergeFlags` (`kSkipSubmessages`, `kDelIfSrcEmpty`), nested repeated iterator, and documented `EnterRepeatedFieldByKey` semantics treating repeated messages as key-value collections.
- Dependencies/integration: depends on allocator, node model, and ProtoVM error layer.
- Risks/study notes: `ParentLink` stores structural context for delete and root detection; API comments highlight schema-agnostic behavior but internal correctness still depends on wire-type compatibility.

## `sources/perfetto/src/protovm/scalar.h`
- Purpose: compact representation of scalar protobuf field values plus original wire type.
- Key symbols: factories `Fixed32`, `Fixed64`, `VarInt`; equality operators compare both type and value.
- Dependencies/integration: shared by `RoCursor`, `RwProtoCursor`, and node variant.
- Risks/study notes: no signedness or zigzag interpretation layer here; consumers work at raw wire-type/value level.

## `sources/perfetto/src/protovm/slab_allocator.h`
- Purpose: generic slab allocator tuned for many fixed-size allocations with O(1) free-list access and slab lookup by 4KB block.
- Key symbols: `Slab<ElementSize, ElementAlign, Blocks4KB>` manages slots inside paged memory; `SlabAllocator` manages full/non-full intrusive lists and `block_4KB_aligned_to_slab_` hash map.
- Dependencies/integration: uses Perfetto paged memory, intrusive lists, flat hash map; relevant for allocator-backed ProtoVM memory management even though actual `Allocator` implementation is not shown here.
- Risks/study notes: compile-time capacity assumptions require at least 128 elements per slab; alignment above 4KB is unsupported; empty slabs are not always freed to avoid allocation thrash.

## `sources/perfetto/src/protovm/test/allocator_unittest.cc`
- Purpose: validates allocator memory-limit enforcement and deallocation accounting.
- Key symbols: `AllocatorTest::TestAllocationRespectsMemoryLimit` exercises node/map-node allocation failure and reuse; byte allocation test checks `DeleteReferencedData`.
- Dependencies/integration: depends on unseen `Allocator` API plus `OwnedPtr<Node>`/`MapNode`.
- Risks/study notes: tests encode an important capacity fact: a `MapNode` allocation effectively consumes room for both map node and nested node, halving expected allocations relative to plain node allocation.

## `sources/perfetto/src/protovm/test/mock_executor.h`
- Purpose: gMock seam for parser tests.
- Key symbols: mocks every virtual `Executor` method, including overloaded `IterateRepeatedField`.
- Dependencies/integration: enables parser unit tests to verify control flow and abort behavior without using real cursors/mutation logic.
- Risks/study notes: overloaded mocks require careful matcher typing, visible in tests via `testing::An<RoCursor*>()` and `RwProto::Cursor*`.

## `sources/perfetto/src/protovm/test/parser_unittest.cc`
- Purpose: verifies parser control flow, cursor selection semantics, nested instruction behavior, and abort-level handling.
- Key symbols: uses `SamplePrograms` to generate VM bytecode and `MockExecutor` expectations to assert call ordering and propagation of `Ok/Error/Abort`.
- Dependencies/integration: lightly integrates with real `RoCursor` only when testing repeated iteration semantics; otherwise isolated through mocked executor.
- Risks/study notes: tests confirm default abort level is break-outer, repeated-field nested instructions run once per element, and parser treats certain select failures as ordinary errors rather than aborts.

## `sources/perfetto/src/protovm/test/protos/incremental_trace.proto`
- Purpose: small proto schema used to model patch/state transformations in ProtoVM tests.
- Key symbols: `Element { id, value, value_fixed32, value_fixed64 }`, `TraceEntry { repeated elements, single_element, id }`, `Patch { elements_to_delete, elements_to_merge, elements_to_set }`.
- Dependencies/integration: drives sample packet/program generation and end-to-end VM behavior.
- Risks/study notes: schema is chosen to cover scalar types, nested messages, repeated fields, and keyed repeated-field patterns via `Element.id`.

## `sources/perfetto/src/protovm/test/ro_cursor_unittest.cc`
- Purpose: exercises `RoCursor` behavior across field entry, repeated traversal, scalar/bytes classification, and wire-type failures.
- Key symbols: uses serialized `TraceEntry` fixtures from `SamplePackets`; asserts `IsOk` vs `IsError` vs `IsAbort` precisely.
- Dependencies/integration: validates the source-side assumptions that parser/executor rely on.
- Risks/study notes: tests show a key semantic split: missing field returns `Error`, but attempting message navigation or byte reads on scalar fields aborts.

## `sources/perfetto/src/protovm/test/rw_proto_unittest.cc`
- Purpose: comprehensive behavior suite for mutable state editing and serialization.
- Key symbols: covers `HasField`, all navigation modes, delete, merge, set, iteration, byte-backed lazy decomposition, invalid cursor use after delete, and several TODO-documented edge cases.
- Dependencies/integration: uses real `Allocator`, `RwProto`, generated test protos, and sample packets.
- Risks/study notes: tests document current limitations clearly: keyed access makes indexed access incompatible, deleting from indexed repeated fields creates holes semantically but serialization collapses via map iteration, arbitrary insert positions are forbidden, and bytes-backed nodes are lazily decomposed on demand.

## `sources/perfetto/src/protovm/test/sample_packets.h`
- Purpose: factory helpers for representative patch/state payloads used across tests.
- Key symbols: builders for one/two-element `TraceEntry`, several `Patch` variants, and `PatchInconsistentWithIncrementalTraceProgram()` which intentionally encodes bad wire type data.
- Dependencies/integration: used by cursor, parser, and VM tests.
- Risks/study notes: the inconsistent patch is important for abort-path coverage because it makes `Element.id` bytes instead of scalar, matching parser expectations but violating wire-type assumptions.

## `sources/perfetto/src/protovm/test/sample_programs.h`
- Purpose: factory helpers for synthetic VM programs covering parser and VM scenarios.
- Key symbols: small instruction programs (`RegLoad`, abort-level variants, `Delete`, `Merge`, `Set`) plus full `IncrementalTraceInstructions()` implementing delete/merge/set patch application using register-backed keyed dst selection.
- Dependencies/integration: directly encodes generated protobuf `VmProgram` messages for tests; mirrors patterns later emitted by the compiler backend.
- Risks/study notes: aliasing-focused programs (`DelAliasedRoot`, `DelAliasedDstInside...`, `DelAndNestedDel`) encode parser safety invariants around deleting saved dst cursors; `IncrementalTraceInstructions` is the most important study artifact for understanding intended VM bytecode idioms.

## `sources/perfetto/src/protovm/test/slab_allocator_unittest.cc`
- Purpose: sanity-checks slab allocator uniqueness, reuse, and alignment across multiple slabs.
- Key symbols: `AllocateAll`, `FreeAll`, pointer uniqueness/alignment checks; `ElementType` is 32-byte aligned and `kSlabCapacity` is chosen to force multiple slabs.
- Dependencies/integration: tests template allocator standalone.
- Risks/study notes: this is a structural test, not a stress or fragmentation test; it validates reverse-order frees too.

## `sources/perfetto/src/protovm/test/utils.cc`
- Purpose: helper converting `std::string` storage into `protozero::ConstBytes`.
- Key symbols: `AsConstBytes`.
- Dependencies/integration: used broadly in tests to feed serialized protos into VM/cursors.
- Risks/study notes: uses `const_cast<char*>` then `reinterpret_cast<uint8_t*>`; safe here because returned view is read-only by convention and string lifetime remains owned by caller.

## `sources/perfetto/src/protovm/test/utils.h`
- Purpose: declaration for test byte-view helper.
- Key symbols: `AsConstBytes(const std::string&)`.
- Dependencies/integration: lightweight shared header for tests.
- Risks/study notes: none beyond the lifetime caveat from the `.cc` implementation.

## `sources/perfetto/src/protovm/test/vm_unittest.cc`
- Purpose: end-to-end verification of `Vm` patch application, clone behavior, error handling, alias-delete safety, and memory accounting.
- Key symbols: uses `SamplePrograms::IncrementalTraceInstructions()` as the primary program and serialized state via `SerializeIncrementalState`.
- Dependencies/integration: exercises real parser, executor, `RwProto`, and `RoCursor` together.
- Risks/study notes: confirms read-only clones reject patches with abort; error handling preserves stacktrace strings; memory usage includes program bytes plus mutable-state allocator usage.

## `sources/perfetto/src/protovm/vm.cc`
- Purpose: top-level ProtoVM runtime object that owns program bytes and either mutable or read-only state.
- Key symbols: public ctor builds `ReadWriteState`; copy ctor materializes a `ReadOnlyState` snapshot; `ApplyPatch`, `SerializeIncrementalState`, `CloneReadOnly`, `GetMemoryUsageBytes`.
- Dependencies/integration: composes `Parser`, `Executor`, `Allocator`, `RwProto`, and `RoCursor`.
- Risks/study notes: read-only mode is implemented by serializing incremental state, not by sharing structures; `ApplyPatch` on read-only VM returns bare abort without stacktrace context.

## `sources/perfetto/src/protovm/vm.h`
- Purpose: declares the VM abstraction and documents architecture.
- Key symbols: nested `ReadWriteState` wires program bytes into parser and initializes mutable state from optional initial bytes; `state_` is `variant<ReadWriteState, ReadOnlyState>`.
- Dependencies/integration: interface boundary consumers use to run compiled programs over incoming patches.
- Risks/study notes: cloning is intentionally private via copy ctor to force `CloneReadOnly()` semantics; initial incremental state is loaded with `SetBytes`, so malformed initial wire data would surface through `RwProto` laziness later.

## `sources/perfetto/src/protozero/BUILD.gn`
- Purpose: GN build definition for protozero core library, related helpers, tests, fuzzers, and benchmarks.
- Key symbols/config: `perfetto_component("protozero")`, `source_set("proto_ring_buffer")`, `source_set("multifile_error_collector")`, many `perfetto_proto_library` test targets, and conditional benchmark target.
- Dependencies/integration: protozero core depends on Perfetto base/include targets; test target aggregates descriptor_diff and filtering unit tests too.
- Risks/study notes: the build graph shows protozero spans both runtime encoding/decoding and host-side tooling; generated descriptor targets are explicitly wired for tests.

## `sources/perfetto/src/protozero/copyable_ptr_unittest.cc`
- Purpose: tests semantics of `protozero::CopyablePtr`.
- Key symbols: local struct `X` with unusual `operator!=` to verify deep-compare behavior rather than pointer compare; tests cover copy, move, and equality operators.
- Dependencies/integration: isolated unit test for pointer utility, not directly tied to ProtoVM.
- Risks/study notes: moved-from `CopyablePtr` remains valid/non-null and resets to default-constructed pointee, which is an unusual contract worth remembering.

## `sources/perfetto/src/protozero/descriptor_diff/BUILD.gn`
- Purpose: build rules for descriptor-diff library, CLI, and tests.
- Key symbols/config: `perfetto_host_executable("protozero_descriptor_diff")`, `source_set("lib")`, and `perfetto_unittest_source_set("unittests")`.
- Dependencies/integration: host tool depends on base/version plus library; library depends on protozero core and `descriptor.pbzero`.
- Risks/study notes: explicit host executable indicates this is build-time/tooling-oriented, not target-runtime-only code.

## `sources/perfetto/src/protozero/descriptor_diff/descriptor_diff.cc`
- Purpose: computes set difference between two serialized `FileDescriptorSet`s by file name.
- Key symbols: internal `GetFiles` extracts file names from descriptor bytes; `DescriptorDiff` streams through minuend fields and skips `file` entries already present in subtrahend.
- Dependencies/integration: uses `protozero::ProtoDecoder`, generated `descriptor.pbzero`, and Perfetto `StatusOr` macros.
- Risks/study notes: matching is name-only, so differing contents with same name are treated as duplicates; unknown top-level fields are preserved verbatim, which keeps nonstandard extensions intact.

## `sources/perfetto/src/protozero/descriptor_diff/descriptor_diff.h`
- Purpose: public API declaration and contract docs for descriptor set subtraction.
- Key symbols: `DescriptorDiff(std::string_view minuend, std::string_view subtrahend)`.
- Dependencies/integration: returns `perfetto::base::StatusOr<std::string>`.
- Risks/study notes: docs make clear output is another serialized `FileDescriptorSet`, not a textual diff.

## `sources/perfetto/src/protozero/descriptor_diff/descriptor_diff_unittest.cc`
- Purpose: validates descriptor diffing across empty, invalid, equal, unknown-field, and selective-removal cases.
- Key symbols: uses `HeapBuffered<FileDescriptorSet>` and pbzero decoders for inspection.
- Dependencies/integration: exercises the library without filesystem or CLI layers.
- Risks/study notes: tests confirm non-`file` fields survive unchanged and malformed field wire types cause failure.

## `sources/perfetto/src/protozero/descriptor_diff/main.cc`
- Purpose: CLI wrapper around descriptor diff library.
- Key symbols/config: options `--minuend`, `--subtrahend`, `--out`, `--version`, `--help`; supports `-`/stdout output path via `dup(fileno(stdout))`.
- Dependencies/integration: uses Perfetto file IO, version, logging, and the `DescriptorDiff` library.
- Risks/study notes: requires both descriptor paths; usage string says “two protobuf descriptor” but behavior is straightforward; output write errors and input read errors are handled separately with exit code 1.

## `sources/perfetto/src/protozero/field.cc`
- Purpose: serializes a decoded protozero `Field` back into wire bytes.
- Key symbols: templated `SerializeAndAppendToInternal` used by string and `vector<uint8_t>` overloads; handles varint, fixed32, fixed64, and length-delimited fields.
- Dependencies/integration: relies on `proto_utils` tag/varint writers and little-endian assumptions.
- Risks/study notes: explicitly unsupported on big-endian architectures; unknown wire type is fatal, not recoverable.

## `sources/perfetto/src/protozero/filtering/BUILD.gn`
- Purpose: GN build graph for proto filtering components, utilities, tests, fuzzers, and benchmarks.
- Key symbols/config: source sets for `message_filter`, `message_filter_config`, parser/generator/common/string_filter`, test-only `filter_util`, generated descriptor targets, and conditional protobuf-full tests.
- Dependencies/integration: shows layering between bytecode parser/generator, string filtering, descriptor-based utilities, and config adapters.
- Risks/study notes: some tests are skipped on component-build combinations mixing protobuf-full and lite, which hints at build-environment sensitivity.

## `sources/perfetto/src/protozero/filtering/filter_bytecode_common.h`
- Purpose: shared opcode definitions for proto filtering bytecode.
- Key symbols: `FilterOpcode` enum includes simple field, range, nested field, string-filter, and string-filter-with-semantic-type opcodes; `kOpcodeMask` / `kOpcodeShift` define packed word encoding.
- Dependencies/integration: consumed by bytecode generator/parser and filtering runtime.
- Risks/study notes: opcode encoding reserves low 3 bits for opcode, so field ids are packed by left-shifting; new opcodes must preserve that contract.

## `sources/perfetto/src/protozero/filtering/filter_bytecode_generator.cc`
- Purpose: builds packed filter bytecode programs, including version-aware overlays for newer semantic-type-aware string filtering.
- Key symbols: `AddSimpleField`, `AddFilterStringField`, `AddSimpleFieldRange`, `AddNestedField`, `EndMessage`, `Serialize`; `BytecodeVersion` gates whether string filtering is emitted directly, downgraded, denied, or emitted into `v54_overlay_`.
- Dependencies/integration: uses `PackedVarInt` serialization, FNV checksuming, and shared opcode constants; output is intended for `FilterBytecodeParser.Load()`.
- Risks/study notes: field ids within a message must be added in strictly increasing order; `Serialize` requires every referenced nested message index to have been closed via `EndMessage`; overlay mechanism is the key compatibility detail for v2 vs v54 bytecode evolution.
