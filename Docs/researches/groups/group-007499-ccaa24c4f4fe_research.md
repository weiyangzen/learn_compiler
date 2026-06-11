## `sources/perfetto/src/trace_processor/core/dataframe/runtime_dataframe_builder_unittest.cc`
- Purpose: exercises `RuntimeDataframeBuilder` end-to-end, especially type inference, nullability, sort/duplicate-state derivation, `_auto_id` injection, integer downcasting, and error propagation through `Build()`.
- Important symbols: `DataframeBuilderTest::BuildDf` builds rows via `TestRowFetcher`; custom `PrintTo` and `operator==` make `ColumnSpec` assertions readable; `VerifyData` validates row materialization against expected storage/layout.
- Dependencies: pulls in dataframe runtime builder, `Dataframe`, `specs.h`, `StringPool`, test helpers, and gTest/gMock matchers like `ElementsAre`.
- Integration role: this is the visible contract for builder semantics. The tests show how consumers should expect columns to be typed (`Uint32`/`Int32`/`Int64`/`Double`/`String`/`Id`), when sortedness degrades to `Unsorted`, and how nullability flips to `SparseNull`.
- Risks: some expectations are intentionally asymmetric, e.g. string/double columns often keep `HasDuplicates` even for unique sorted samples, so downstream code must not assume duplicate-state precision across all types. Error tests also show builder can enter a terminal error state where subsequent `Build()` fails.
- Study notes: useful cases to read first are mixed int/double promotion, non-representable `int64_t` to `double`, all-null columns defaulting to nullable `Uint32`, and `Id`/`SetIdSorted` inference.

## `sources/perfetto/src/trace_processor/core/dataframe/specs.h`
- Purpose: central type/specification layer for dataframe queries and schemas, covering filter/sort/distinct/limit specs plus runtime and compile-time dataframe column specs.
- Important symbols: `FilterSpec`, `DistinctSpec`, `SortSpec`, `LimitSpec`, `ColumnSpec`, `DataframeSpec`, `TypedColumnSpec`, `TypedDataframeSpec`, `CreateTypedDataframeSpec`, and `CreateTypedColumnSpec`.
- Dependencies: re-exports many core type tags from `common/*_types.h` and `ValueFetcher`, so callers can use `dataframe::Uint32`, `dataframe::Eq`, `dataframe::SparseNull`, etc. without qualifying `core::`.
- Integration role: `ColumnSpec` is the runtime schema currency used by tests and likely planning; `Typed*Spec` bridges compile-time metadata to runtime `DataframeSpec`, including mutator types derived from storage/nullability.
- Risks: `TypedDataframeSpec` requires at least one column via `static_assert`; `mutate_variant` is manually enumerated and must stay aligned with supported storage types; compile-time helpers assume `StorageType::VariantTypeAtIndex` mappings are stable.
- Study notes: the most useful subtlety is `TypedColumnSpec::mutate_type`, which becomes `std::optional<...>` for nullable columns and plain value type for `NonNull`.

## `sources/perfetto/src/trace_processor/core/dataframe/typed_cursor.cc`
- Purpose: implements `TypedCursor` execution and cursor re-preparation when underlying dataframe/query metadata changed.
- Important symbols: `ExecuteUnchecked()` lazily rebuilds the prepared cursor if mutation counts changed; `PrepareCursorInternal()` calls `dataframe_->PlanQuery(...)`, `PrepareCursor(...)`, rebuilds `filter_value_mapping_`, and clears filter state arrays.
- Dependencies: relies on `Dataframe::PlanQuery`, `Dataframe::PrepareCursor`, `Cursor<Fetcher>`, and mutation tracking exposed by `TypedCursor`.
- Integration role: this is the runtime bridge from typed filter setters to the generic cursor execution engine; it caches query plans until column/non-column mutation counters change.
- Risks: `PERFETTO_CHECK(plan.ok())` makes planning failure fatal here rather than recoverable; reprepare resets all filter values/list states, so callers must set filters again after `Reset()` or a mutation-triggered rebuild.
- Study notes: `source_index -> value_index` remapping is key because planned filters may reorder/drop input filters.

## `sources/perfetto/src/trace_processor/core/dataframe/typed_cursor.h`
- Purpose: typed façade over `Cursor` that provides typed cell access/mutation and typed filter value setup for prepared dataframe queries.
- Important symbols: `FilterValue` variant supports `nullptr_t`, `int64_t`, `double`, `const char*`; nested `Fetcher` implements `ValueFetcher`; `SetFilterValueUnchecked`, `SetFilterValueListUnchecked`, `ExecuteUnchecked`, `GetCellUnchecked`, and `SetCellUnchecked`.
- Dependencies: uses dataframe query specs, `Cursor`, `ValueFetcher`, `Slab`, and direct access to `Dataframe` internals such as `column_ptrs_` and `non_column_mutations_`.
- Integration role: callers can construct it with mutable or const `Dataframe*`; it tracks mutation counters for all filter/sort columns and only re-plans when relevant state changed.
- Risks: many APIs are explicitly `Unchecked`; wrong filter index or stale caller-owned list memory will not be guarded. `SetCellUnchecked` uses `const_cast` after only a debug check on `mutable_`, so misuse in release builds would be dangerous.
- Study notes: `FilterValueListState` is intentionally zero-allocation and caller-owned, which matters for repeated `IN` filters.

## `sources/perfetto/src/trace_processor/core/dataframe/types.h`
- Purpose: defines low-level physical dataframe representations: indexes, storage buffers, null overlays, specialized storage, and complete `Column`.
- Important symbols: `Index`, `Storage` with typed `FlexVector` alternatives plus `Id` pseudo-storage, `NullStorage` (`NonNull`, `SparseNull`, `DenseNull`), `SpecializedStorage::SmallValueEq`, and `Column`.
- Dependencies: built on `StorageType`, `Nullability`, `SortState`, `DuplicateState`, `BitVector`, `FlexVector`, `Slab`, and `StringPool::Id`.
- Integration role: this is the ABI-like substrate the dataframe and interpreter layers operate over. `Storage::data()` exports raw pointer variants; `NullStorage` exposes null bitvectors and optional prefix-popcount support for sparse null access.
- Risks: `Id` columns have no backing buffer and are represented by a null `IdDataTag*`, so generic code must branch correctly. `SparseNull::prefix_popcount_for_cell_get` is documented as unsuitable for mutation paths. Several switch defaults are fatal if type variants drift.
- Study notes: `SpecializedStorage::SmallValueEq` is the main optimization hook visible here, targeting sorted, non-duplicate, small-range equality lookups.

## `sources/perfetto/src/trace_processor/core/interpreter/BUILD.gn`
- Purpose: GN build definition for the interpreter subsystem, its test utilities, unit tests, and optional benchmarks.
- Important configuration: `source_set("interpreter")` packages the bytecode VM sources; `source_set("bytecode_interpreter_test_utils")` is `testonly`; `perfetto_unittest_source_set("unittests")` builds `bytecode_interpreter_unittest.cc`; `source_set("benchmarks")` is gated by `enable_perfetto_benchmarks`.
- Dependencies: core interpreter code depends on base, regex, containers, glob util, common, and util modules; tests and benchmarks additionally depend on dataframe and gtest/benchmark targets.
- Integration role: clearly separates production VM code from reusable test parsing/helpers, which benchmarks also consume.
- Risks: benchmark coverage is compile-time optional, so performance-sensitive heuristics in the implementation may not be continuously exercised in all builds.
- Study notes: this file is the quickest map of subsystem boundaries and which source files are considered public production surface vs support code.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_builder.cc`
- Purpose: implements low-level bytecode construction helpers, especially scratch-register reuse and raw opcode emission.
- Important symbols: `FindBestFitSlot`, `FindSlotByRegisters`, `GetOrCreateScratchRegisters`, `AllocateScratch`, `MarkScratchInUse`, `ReleaseScratch`, `IsScratchInUse`, `AddRawOpcode`.
- Dependencies: depends on instruction types like `AllocateIndices`, `Index<...>()`, and register handle types from the interpreter core.
- Integration role: higher-level planners can allocate scratch slabs/spans without manually managing register lifetimes, while emitting the matching `AllocateIndices` bytecode.
- Risks: scratch slot identity is matched only by slab-register index, not span; `GetOrCreateScratchRegisters` itself does not mark the slot in use, so callers must follow the protocol.
- Study notes: reuse policy is best-fit among free slots, minimizing oversizing but still preserving stable register identities.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_builder.h`
- Purpose: declares the reusable bytecode builder API for register allocation, scratch management, and opcode appending.
- Important symbols: `AllocateRegister<T>()`, `ScratchRegisters`, `GetOrCreateScratchRegisters`, `AllocateScratch`, `AddOpcode<T>()`, `AddRawOpcode`, and accessors for `bytecode()` and `register_count()`.
- Dependencies: uses `Bytecode`, register handles, `Slab<uint32_t>`, and `Span<uint32_t>`.
- Integration role: forms the assembly-like layer beneath query/tree planners; it does not know dataframe semantics, only register and opcode mechanics.
- Risks: scratch lifetime is manual; forgetting `ReleaseScratch` can pessimize reuse. `AddOpcode<T>()` is unchecked static downcast over `Bytecode`, so option/type mismatches would be catastrophic.
- Study notes: comments explicitly position this as a low-level primitive intended for domain-specific builders above it.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_core.h`
- Purpose: defines the compact bytecode record and generic execution-cost model types.
- Important symbols: `Bytecode { uint32_t option; std::array<uint8_t,36> args_buffer; }`, cost tag structs (`FixedCost`, `LogPerRowCost`, `LinearPerRowCost`, `LogLinearPerRowCost`, `PostOperationLinearPerRowCost`), `Cost` variant, `BytecodeVector`.
- Dependencies: only standard headers plus `base::SmallVector`.
- Integration role: every instruction is serialized into a 40-byte-or-smaller trivially-copyable record, which the interpreter switch-dispatches over.
- Risks: `args_buffer` is fixed-size; macro-generated instruction layouts must fit or static assertions fail. The cost model is metadata only here, not enforcement.
- Study notes: the explicit `sizeof(Bytecode) <= 40` constraint is a strong signal that bytecode density matters for cache behavior.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_instruction_macros.h`
- Purpose: macro/meta-programming layer that defines instruction field enums, packed-argument accessors, offset tables, and debug stringification.
- Important symbols: `kMaxBytecodeArgs`, `MakeOffsetsArray`, `TemplatedBytecode1`, `TemplatedBytecode2`, and the `PERFETTO_DATAFRAME_BYTECODE_IMPL_N` macro family.
- Dependencies: uses tuple introspection, `Bytecode`, logging, compiler hints, and bytecode string formatting helpers.
- Integration role: all instruction structs in `bytecode_instructions.h` use these macros to describe their fields while sharing a uniform `args_buffer` packing scheme.
- Risks: alignment is checked only by logging in `MakeOffsetsArrayImpl`, while size overflow is a compile-time `static_assert`; reinterpret-cast field access assumes offsets remain correctly aligned. There is also a typo in `UnusedForWarningSuppresssion`.
- Study notes: the macro family auto-pads to 9 fields with `uint32_t` placeholders, simplifying uniform metadata arrays used by test parsing.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_instructions.h`
- Purpose: declares the full bytecode instruction set, instruction-cost metadata, and the opcode-indexing machinery.
- Important symbols: instruction structs such as `InitRange`, `AllocateIndices`, `CastFilterValue*`, `SortedFilter*`, `FilterIn*`, `CopyToRowLayout*`, `Distinct`, `SortRowLayout`, `FilterTreeState`, `PropagateTreeDown`; macro lists `PERFETTO_DATAFRAME_BYTECODE_FVF_LIST` and `_STATE_ONLY_LIST`; `BytecodeVariant`; `Index()` overloads.
- Dependencies: heavily tied to common type tags (`StorageType`, ops, nullability), register handle types, and instruction macros.
- Integration role: this is the canonical opcode inventory used by the builder, interpreter dispatch, string parser, and tests. Template type-set ordering directly determines opcode numbering.
- Risks: opcode numbering depends on `BytecodeVariant` order; reordering the macro lists changes ABI/internal encoding. Many `kCost` comments admit current cost constants are heuristic rather than benchmark-backed.
- Study notes: the FVF/state-only split is important because it drives separate dispatch macros in the interpreter implementation.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter.h`
- Purpose: public template interface for the bytecode VM, parameterized by a `ValueFetcher` implementation.
- Important symbols: `Interpreter<FilterValueFetcherImpl>`, `Initialize`, `Execute`, `GetRegisterValue`, and `SetRegisterValue`.
- Dependencies: requires `ValueFetcher`, `BytecodeVector`, register state types, and `StringPool`.
- Integration role: provides the minimal runtime shell around `InterpreterState`; actual opcode behavior is defined in `bytecode_interpreter_impl.h`.
- Risks: move is disabled because state is large; callers must include the impl header or otherwise instantiate `Execute`. Register accessors are type-sensitive but unchecked beyond variant type assumptions.
- Study notes: this header is intentionally thin; almost all interesting behavior lives in the templated impl and outlined `.cc` helpers.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_benchmark.cc`
- Purpose: benchmarks hot interpreter paths for equality filtering, `IN` filtering, and sorting over large synthetic columns.
- Important symbols: `BM_BytecodeInterpreter_LinearFilterEqUint32`, `...String`, `...InUint32`, `...InId`, `BM_FilterIn_IndexedBinarySearch`, `BM_FilterIn_IndexedLinearScan`, `BM_BytecodeInterpreter_SortUint32`, `...SortString`; helper `IndexedFilterInSetup`; env-gated `FilterInConstantSweepingArgs`.
- Dependencies: uses benchmark library, interpreter test utils to parse textual bytecode, dataframe column/storage types, `StringPool`, and random/sort helpers.
- Integration role: validates the empirical constants mentioned in implementation comments, especially the indexed `FilterIn` threshold between binary-search and linear-scan strategies.
- Risks: benchmarks embed raw textual register layouts and sentinel register `4294967295`, so they are brittle to instruction schema changes. Environment variables control whether the broad threshold sweep runs.
- Study notes: these benchmarks are a useful executable spec for expected register conventions and for why certain thresholds exist in `bytecode_interpreter_impl.h`.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_impl.cc`
- Purpose: holds non-inline, heavier opcode implementations and helper algorithms for sorting, distinct, glob/regex filtering, tree compaction, and propagate-down tree aggregation.
- Important symbols: `SortRowLayoutImpl`, `FinalizeRanksInMapImpl`, `DistinctImpl`, `StringFilterGlobImpl`, `StringFilterRegexImpl`, `LimitOffsetIndices`, `CopySpanIntersectingRange`, `InitRankMap`, `CollectIdIntoRankMap`, `TranslateSparseNullIndices`, `StrideTranslateAndCopySparseNullIndices`, `FilterTreeState`, `PropagateTreeDown`.
- Dependencies: uses `StringPool`, `BitVector`, radix-sort helpers, regex/glob utilities, `FlatHashMap`, `TreeState`-related types, and scratch buffers stored in interpreter state.
- Integration role: offloads code-size-heavy logic from the header-only interpreter path while still operating on VM registers and bytecode-defined structs.
- Risks: several routines assume preallocated scratch buffers and valid tree invariants; mistakes here can corrupt in-place compaction. `DistinctImpl` hashes `string_view`s over row-layout bytes, so correctness depends on buffer immutability during dedup. Regex creation failure silently yields no matches.
- Study notes: tree support is entirely visible here: `BuildP2CFromTreeState` builds CSR-style parent-to-children caches, `FilterTreeState` reparents survivors, and `PropagateTreeDown` performs BFS-based downward aggregation for numeric storage types only.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_impl.h`
- Purpose: main header-only implementation of bytecode execution, casting, filtering, sorting-key encoding, `IN` handling, and opcode dispatch.
- Important symbols: comparator helpers, generic `Filter`/`IdentityFilter`, `GetComparableRowLayoutRepr`, inline opcode handlers (`InitRange`, `AllocateIndices`, `Iota`, `NullFilter`, `SortedFilter`, `LinearFilterEq`, `IndexedFilterEq`, `CopyToRowLayout`, `FindMinMaxIndex`), cast helpers (`CastFilterValueToInteger`, `...ToDouble`, `...ToString`), `CastFilterValueList`, `FilterIn` strategy split, and final `Interpreter::Execute` switch.
- Dependencies: spans nearly the entire subsystem: common op/null/storage/tree types, bytecode instruction declarations, interpreter state/registers, string pool, bit vectors, slabs, ranges, and outlined `.cc` helpers.
- Integration role: this is the execution engine. It interprets `bytecode.option` as a `BytecodeVariant` index and dispatches to specialized templated handlers generated by instruction macro lists.
- Risks: heavy reliance on unchecked variant access and raw pointer arithmetic makes invariants critical. `FilterIn` and cast logic encode subtle SQL-like semantics for invalid comparisons; changes here can alter query results. String filtering has specialized equality/glob/regex paths with different performance characteristics. Dispatch has no default recovery path beyond `PERFETTO_ASSUME(false)`.
- Study notes: the most important areas are `HandleInvalidCastFilterValueResult`, numeric/string cast semantics, `IndexToStorageIndex` for nullable indexed scans, and the documented threshold-based `FilterIn` strategy selection.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_state.h`
- Purpose: defines the interpreter register file and typed helpers for reading/writing registers and storage pointers.
- Important symbols: `InterpreterState { bytecode, registers, string_pool }`, `Initialize`, `ReadFromRegister`, `MaybeReadFromRegister`, `ReadStorageFromRegister`, `WriteToRegister`.
- Dependencies: `RegValue`, register handle types, `BytecodeVector`, `StringPool`, and `StoragePtr`.
- Integration role: all opcode handlers manipulate VM state through this API, using typed handles instead of raw indices where possible.
- Risks: `ReadFromRegister` and `ReadStorageFromRegister` assume the register contains the expected variant alternative; misuse becomes unchecked UB-like behavior. Sentinel register index `UINT32_MAX` is treated as “absent” in `MaybeReadFromRegister`.
- Study notes: `ReadStorageFromRegister` explicitly documents the `Id` case where the stored pointer is null and callers must interpret row index as the value.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_test_utils.h`
- Purpose: reusable test/benchmark support for interpreter bytecode parsing, fake filter fetchers, and quick dataframe-column construction.
- Important symbols: `Fetcher` test implementation of `ValueFetcher`, stringification helpers (`ValToString`, `OpToString`, `ResultToString`), `ParseBytecode`, `ParseBytecodeToVec`, `GetSpan`, and helpers like `CreateNonNullColumn`, `CreateSparseNullableColumn`, `CreateDenseNullableStringColumn`.
- Dependencies: uses instruction metadata arrays (`kOffsets`, `kNames`, `BytecodeVariant`), string utilities, dataframe types, `StringPool`, `BitVector`, `FlexVector`, and common type tags.
- Integration role: lets tests and benchmarks author bytecode in readable text form and synthesize realistic column/null-storage fixtures without constructing all internals manually.
- Risks: `ParseBytecode` only parses numeric field payloads by byte width and strips wrapper text heuristically, so it is tightly coupled to current string formatting conventions and instruction metadata order. `Fetcher` hardcodes `idx == 0`.
- Study notes: this file is the best guide to human-readable bytecode syntax and to how registers/handles are represented in tests.
