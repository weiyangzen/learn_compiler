## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_unittest.cc`
Purpose: exhaustive unit coverage for the bytecode interpreter’s register setup, typed filter casting, range/index transforms, null handling, sorting/distinct, tree-related helpers, and indexed/non-indexed `IN`/equality filter paths. The `BytecodeInterpreterTest` fixture builds an `Interpreter<Fetcher>`, injects register values by type, and executes bytecode strings parsed by test utilities; helpers like `AddColumn`, `GetStoragePtr`, and `GetNullBv` let tests simulate dataframe storage and null overlays. Important symbols include `CreateFilterInResult`, `CreateNoneMatch`, parameterized `CastTestCase`, and many instruction families: `SortedFilter`, `NonStringFilter`, `StringFilter`, `NullFilter`, `PrefixPopcount`, `Distinct`, `SortRowLayout`, `FilterIn`, `LinearFilterEq`, `Propagate`-adjacent tree state helpers, and rank-map instructions.

Dependencies are broad: interpreter core/types/registers, dataframe column/storage types, `StringPool`, `BitVector`, `FlexVector`, `Slab`, `Span`, `Range`, and gtest/gmock. Integration role: this file documents the interpreter’s expected semantic contract more clearly than headers do, especially for tricky cases like invalid cast results (`AllMatch`/`NoneMatch`), sparse-null index translation, string pool ordering vs lexicographic ordering, and in-place filtering behavior. Risks: many tests rely on exact bytecode string spellings and implicit register layouts, so refactors to instruction names/arguments can create high maintenance churn; several tests encode subtle behavioral invariants in comments rather than reusable abstractions. Study notes: this is the best entry point for understanding observable behavior of each opcode family and how register payload variants are meant to be combined.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_registers.h`
Purpose: defines the typed virtual-register interface used by the bytecode interpreter. `HandleBase`, `RwHandle<T>`, `ReadHandle<T>`, and `WriteHandle<T>` provide index-only typed handles, with static assertions on non-MSVC builds that they remain trivial and `uint32_t`-sized. Core payload types are `Empty`, `StoragePtr`, `NullBitvector`, `StringIdToRankMap`, and the `RegValue` variant that enumerates all currently storable register values.

Dependencies include `StorageType`, `StringPool`, `BitVector`, `Range`, `Slab`, `Span`, and interpreter result types from `interpreter_types.h`. Integration role: this is the ABI-like boundary for instruction implementations and the interpreter runtime; every opcode implicitly depends on the exact variant alternatives and handle typing here. Risks: `RegValue` growth couples many translation units and can become fragile if instruction implementations assume a specific variant layout; `StoragePtr` is raw/untyped beyond the paired `StorageType`, so mismatches are runtime hazards. Study notes: `NullBitvector` is especially important because it unifies dense-null and sparse-null handling by optionally carrying a lazily computed prefix-popcount cache.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_to_string.cc`
Purpose: converts bytecode instructions and their typed arguments into human-readable strings. `ArgToString` overloads cover raw integers, register handles, op/type-set wrappers (`NonNullOp`, `FilterValueHandle`, `BoundModifier`, `SortDirection`, `NullsLocation`), `BytecodeFieldToString` filters out padding fields, `BytecodeFieldsFormat` joins formatted fields, and `ToString(const Bytecode&)` reconstructs a typed opcode from the raw option/args buffer using the `PERFETTO_DATAFRAME_BYTECODE_LIST` macro expansion.

Dependencies: `bytecode_instructions.h`, `bytecode_registers.h`, `interpreter_types.h`, sort-type enums, `base::StackString`, and variant helpers. Integration role: this underpins debugging, test readability, and any diagnostics that need stable textual bytecode output. Risks: the `switch` depends on the macro list and raw variant index mapping staying synchronized; a missing opcode falls into `PERFETTO_FATAL`. Study notes: the formatting path is intentionally generic, suggesting individual instruction structs expose a `ToString()` built on these helper functions.

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_to_string.h`
Purpose: declaration surface for bytecode stringification helpers. It exposes the argument-formatting overloads, field-formatting helpers, and top-level `ToString(const Bytecode&)`.

Dependencies are minimal: sort/common interpreter types, register handle base types, and `StackString`. Integration role: shared utility header for instruction definitions and debugging code. Risks are low; the main coupling is signature stability with instruction `ToString()` implementations. Study notes: `Bytecode` is only forward-declared here, keeping compile-time dependencies narrow.

## `sources/perfetto/src/trace_processor/core/interpreter/interpreter_types.h`
Purpose: central type taxonomy for the interpreter and bytecode generator. It defines `TypeSet` aliases for storage/op categories (`NonStringType`, `StringOp`, `NullOp`, `BoundModifier`, `EqualRangeLowerBoundUpperBound`, `MinMaxOp`, etc.), filter handles/results (`FilterValueHandle`, `CastFilterValueResult`, `CastFilterValueListResult`), and the large mutable `TreeState` used by tree bytecodes. `CastFilterValueResult` encodes three-state validity (`kValid`, `kAllMatch`, `kNoneMatch`) and a variant payload; `CastFilterValueListResult` stores deduplicated membership data as typed hashmap/value-list/bitvector.

Dependencies: storage/null/op/tree common types, `StringPool`, `BitVector`, `FlexVector`, `Slab`, `TypeSet`, and hash-map/variant utilities. Integration role: this header is the semantic schema for both generated bytecode and runtime registers; the type-set aliases drive template dispatch across many opcode families. Risks: dense use of `TypeSet` and variant-index-based typing makes compile-time dispatch compact but brittle to reordering; `TreeState` is a large mutable bag of buffers, so lifecycle and aliasing mistakes can be costly. Study notes: understanding `CastFilterValueListResult::Init/Clear` and `TreeState::PropagateDownSpec` is key for reading indexed `IN` filters and tree propagation logic.

## `sources/perfetto/src/trace_processor/core/plugin/BUILD.gn`
Purpose: GN target definition for the core plugin subsystem. The `plugin` source set includes `plugin.cc`, `plugin.h`, `registration.h`, and `static_table_function.cc`, with dependencies on base infrastructure, trace-processor basic types, containers, dataframe, type, and util code.

Integration role: packages plugin registration/runtime interfaces as a reusable core unit for trace processor builds. Risks are mainly build-graph related: because plugin templates intentionally force header inclusion/linkage of dependencies, incorrect GN deps will surface here. Study notes: this target is small but foundational; the dependency list shows plugin registration touches SQL, dataframe, and trace ingestion extension points.

## `sources/perfetto/src/trace_processor/core/plugin/plugin.cc`
Purpose: runtime implementation of plugin registration discovery and dependency ordering. A global intrusive linked list head `g_plugin_head` accumulates `PluginRegistration` instances created by static initializers; `BuildPluginSet()` collects them, verifies dependencies exist, performs Kahn topological sort, resolves dependency indices into sorted positions, and returns a cached `PluginSet`. `PluginBase` virtuals default to no-ops, while `GetPluginSet()` memoizes the sorted result in `base::NoDestructor`.

Dependencies: `plugin.h`, `FlatHashMap`, logging/assertion facilities, and standard containers. Integration role: this is the one-time bootstrapping path that converts per-translation-unit plugin registrations into an ordered factory plan consumable by `TraceProcessorImpl`. Risks: static-registration order is intentionally ignored, but registration still depends on global constructors running; dependency cycles or missing deps crash via `PERFETTO_CHECK`, not recoverable status. Study notes: the sorted `dep_indices` are pre-resolved, so later plugin instantiation can avoid repeated id lookups.

## `sources/perfetto/src/trace_processor/core/plugin/plugin.h`
Purpose: defines the plugin framework’s public API and registration macro. `PluginTag<T>` gives each plugin type a unique runtime ID via a static-address token; `PluginBase` exposes lifecycle hooks for importers, dataframes, SQLite modules/functions, and timestamp bounds; `Plugin<Self, Deps...>` adds CRTP-based identity and typed dependency access. It also defines `PluginRegistration`, `PluginSet`, `GetPluginSet()`, and `PERFETTO_TP_REGISTER_PLUGIN`.

Dependencies: `registration.h`, `type_set.h`, and forward declarations for SQL/trace processor types. Integration role: this header is the extension contract for all plugins, enforcing compile-time dependency declaration and enabling runtime topological sort. Risks: the registration macro relies on global constructors and static storage; dependency lookup via `dependency<T>()` assumes `resolved_deps_` was populated in topological order matching `TypeSet<Deps...>`. Study notes: the comments explicitly describe the intended GN/link/runtime failure modes, which is useful for understanding why dependencies are template parameters rather than metadata strings.

## `sources/perfetto/src/trace_processor/core/plugin/registration.h`
Purpose: shared registration structs for SQL functions, aggregates, window functions, dataframes, SQLite modules, and dynamic/static table functions. Key symbols are `FunctionRegistration`, `AggregateFunctionRegistration`, `WindowFunctionRegistration`, `PluginDataframe`, `SqliteModuleRegistration`, helper templates `MakeSqliteModule`, and abstract `StaticTableFunction` with nested `Cursor`.

Dependencies: `base::Status`, SQL basic types, dataframe specs, and SQLite C API forward declarations. Integration role: this header is the data interchange layer between plugins and the core SQL/trace-processor initialization code. Risks: many fields are raw pointers/function pointers with optional destructors, so ownership must be set correctly by callers; `StaticTableFunction::Cursor` stores last-run status/dataframe pointer and assumes callers respect that protocol. Study notes: `PluginDataframe.indexes` is a post-finalization attachment mechanism, not an index object itself.

## `sources/perfetto/src/trace_processor/core/plugin/static_table_function.cc`
Purpose: provides out-of-line virtual destructors for `StaticTableFunction` and `StaticTableFunction::Cursor`. This keeps vtable emission centralized and the interface header lighter.

Dependencies are only `registration.h`. Integration role: minor linkage support for the plugin target. Risks are negligible. Study notes: presence of this file confirms `StaticTableFunction` is intended as a stable polymorphic boundary.

## `sources/perfetto/src/trace_processor/core/tree/BUILD.gn`
Purpose: GN target for tree transformation support. The `tree` source set bundles propagate-spec parsing, tree column storage/building, and `TreeTransformer`, depending on common/dataframe/interpreter/util code and owned SQL values.

Integration role: exposes tree-specific dataframe transformation machinery as a separate core module. Risks: direct dependency on interpreter means tree logic is tightly coupled to bytecode implementation details. Study notes: the build file makes the architectural split clear: tree handling is a consumer of interpreter infrastructure, not part of the interpreter target itself.

## `sources/perfetto/src/trace_processor/core/tree/propagate_spec.cc`
Purpose: parses user-facing propagate specs of the form `AGG(source_col) AS output_col`. `ParsePropagateSpec` trims input, case-normalizes aggregate names, validates parentheses and `AS` token boundaries, maps aggregate names to `PropagateAggOp`, and returns structured `PropagateSpec` or detailed error status.

Dependencies: `status`, `StatusOr`, and string utilities. Integration role: converts textual propagation configuration into the typed specs later consumed by `TreeTransformer::PropagateDown`. Risks: `AS` detection is simple substring search with whitespace checks, so unusual quoting/identifiers are not supported here; only `SUM/MIN/MAX/FIRST/LAST` are accepted. Study notes: error messages are explicit and suitable for surfacing to users.

## `sources/perfetto/src/trace_processor/core/tree/propagate_spec.h`
Purpose: declares `PropagateSpec` and the parser. The struct is minimal: aggregate op plus source/output column names.

Dependencies: `tree_types.h` and `StatusOr`. Integration role: type bridge between textual configuration and tree propagation planning. Risks are low. Study notes: aliases `perfetto::trace_processor::tree` to `core::tree`, suggesting intended public-ish consumption outside the core namespace.

## `sources/perfetto/src/trace_processor/core/tree/tree_columns.h`
Purpose: defines a compact in-memory representation of tree-structured data. `TreeColumns` stores normalized parent pointers plus per-column raw byte data and dense null bitvectors; each `Column` records `StorageType`, `elem_size`, `Slab<uint8_t> data`, and optional `BitVector null_bv`.

Dependencies: storage types, `BitVector`, and `Slab`. Integration role: this is the owned intermediate representation between row-wise dataframe construction and bytecode-driven tree transformation. Risks: raw byte storage pushes type safety to callers; comments state sparse nulls and sort state are intentionally not preserved. Study notes: column names and columns remain positionally aligned, and parent values are row indices, not original ids.

## `sources/perfetto/src/trace_processor/core/tree/tree_columns_builder.cc`
Purpose: converts runtime-built raw dataframe columns into `TreeColumns`. `FlexVectorToSlab` copies typed flex-vector storage into raw bytes; `ConvertRawColumn` supports only `Int64`, `Double`, and `String` raw storage, defaulting all-null columns to zero-filled `Int64`; `TreeColumnsBuilder::Build()` validates the first two columns as `id` and `parent_id`, builds an `id -> row` map, normalizes parent ids into row indices or `kNullParent`, and converts all columns into tree storage.

Dependencies: runtime/adhoc dataframe builders, `StringPool`, storage/tree types, `FlatHashMap`, `FlexVector`, `Slab`, status helpers, and logging. Integration role: this is the ingestion step that canonicalizes arbitrary row input into a tree-normalized layout suitable for `TreeTransformer`. Risks: duplicate ids silently overwrite earlier rows in `id_to_row`; only a narrow storage-type subset is accepted from raw columns; all-null columns becoming `Int64` is a convention downstream code must tolerate. Study notes: parent lookup failure is a hard status error, so trees must be closed over the provided id set.

## `sources/perfetto/src/trace_processor/core/tree/tree_columns_builder.h`
Purpose: move-only wrapper around `RuntimeDataframeBuilder` specialized for building `TreeColumns` row-by-row. It forwards `AddRow` to the underlying builder and exposes `Build()` plus `status()`.

Dependencies: `StringPool`, runtime dataframe builder, `TreeColumns`, and status types. Integration role: simplifies tree ingestion by reusing dataframe type inference/null tracking before converting into the tree-specific representation. Risks: callers must obey the convention that columns 0 and 1 are `id` and `parent_id`; `Build()` is rvalue-only, reflecting ownership transfer. Study notes: constructor forces dense-null tracking via the underlying builder options.

## `sources/perfetto/src/trace_processor/core/tree/tree_transformer.cc`
Purpose: implements composable tree filtering and propagation by compiling bytecode and executing it over a `TreeState`. Constructor emits initial bytecode to materialize the full row index span (`InitRange`, `AllocateIndices`, `Iota`) and allocates a persistent `TreeState` register. `FilterTree` translates dataframe `FilterSpec`s into cast, null-pruning, and string/non-string filter opcodes, then appends `FilterTreeState`; `PropagateDown` validates source columns, appends output columns, records propagation metadata, and emits `PropagateTreeDown`; `ToDataframe()` either directly rebuilds output in the no-op case or constructs/moves a `TreeState`, initializes interpreter registers (`StoragePtr`, `NullBitvector`), executes accumulated bytecode, and reconstructs a final dataframe from transformed state.

Dependencies are extensive: tree/dataframe/common types, owned SQL values, bytecode builder/instructions/interpreter, string pool, `Range`, `Slab`, `Span`, `BitVector`, and status helpers. Integration role: this file is the main bridge between high-level tree operations and the generic bytecode interpreter, effectively treating tree transforms as a compiled query plan. Risks: operations are appended incrementally and stateful, so ordering matters; filter values must outlive deferred execution, hence the `OwnedSqlValue` accumulation; propagation forbids `String` and `Id` columns explicitly. Study notes: `BuildDataColumns` and `PushColumnValue` show how raw byte/tree-state storage maps back into dataframe rows, and `RegInit` shows how late-bound registers are populated only at execution time.

## `sources/perfetto/src/trace_processor/core/tree/tree_transformer.h`
Purpose: declaration of the tree transformation pipeline. Exposes `ResolveColumn`, `column_type`, `FilterTree`, `PropagateDown`, and rvalue-only `ToDataframe()`, plus internal bookkeeping structs `RegInit` and `PropagateInfo`.

Dependencies: dataframe specs/dataframe, tree columns/specs, `OwnedSqlValue`, `StorageType`, `StringPool`, and a forward declaration of `BytecodeBuilder`. Integration role: public façade for tree transformations, hiding the bytecode compilation details from callers. Risks: mutable internal accumulation means one instance is effectively a single-use plan builder/executor; later filters can reference propagated columns only because `PropagateDown` mutates `cols_`. Study notes: comments explicitly document the reparenting semantics for filtered-out nodes and the lifetime requirement for string/blob filter values.

## `sources/perfetto/src/trace_processor/core/util/BUILD.gn`
Purpose: GN packaging for low-level utility containers/types used throughout trace processor core. `source_set("util")` exports headers-only utilities like `bit_vector.h`, `flex_vector.h`, `range.h`, `slab.h`, `sort.h`, `span.h`, and `type_set.h`; `perfetto_unittest_source_set("unittests")` builds focused unit tests; optional benchmark target is gated by `enable_perfetto_benchmarks`.

Integration role: foundational target for many other subsystems, including interpreter and tree code. Risks are mainly ABI/build stability because these headers are widely included. Study notes: utilities are mostly header-only, with tests and benchmarks separated cleanly.

## `sources/perfetto/src/trace_processor/core/util/bit_vector.h`
Purpose: compact, performance-oriented bitset implementation for trace-processor workloads. It supports creation with preset size/value, append and bulk append, bit mutation/query, per-word popcount helpers, `PackLeft` filtering of `uint32_t` sequences, prefix-popcount generation, cloning, in-place compaction via PEXT-like extraction, resize/shrink/clear operations, and internal word-level packing. Important implementation details include `FlexVector<uint64_t>` backing storage, x64 `_pext_u64` acceleration when enabled, and `CompactInPlace`’s bit packing across word boundaries.

Dependencies: build-config/compiler macros, logging, bit helpers, `FlexVector`, and `Slab`. Integration role: used pervasively for null tracking, dense membership tests, prefix-popcount caches for sparse-null translation, and filtering. Risks: API is intentionally low-level and relies on size/alignment invariants; many methods are unchecked except debug assertions, and `PackLeft` assumes source values are valid bit indices. Study notes: `Compact` is a notable advanced primitive that reuses the source storage buffer, which matters for performance and move-only semantics.

## `sources/perfetto/src/trace_processor/core/util/bit_vector_unittest.cc`
Purpose: broad behavioral tests for `BitVector`. Coverage includes construction, push/set/clear/change, word-boundary behavior, `count_set_bits_until_in_word`, `PackLeft`, prefix popcount, resize semantics, and especially `Compact` across empty/single-word/cross-word/spillover/non-aligned cases.

Dependencies: `bit_vector.h` and gtest/gmock. Integration role: regression protection for a performance-critical primitive whose correctness underpins null handling and filtering elsewhere. Risks: tests are value-oriented but do not cover performance-sensitive SIMD/x64 paths separately; comments still make boundary assumptions explicit. Study notes: helper conversions `BvFromStr`/`BvToStr` make the `Compact` semantics easy to reason about.

## `sources/perfetto/src/trace_processor/core/util/flex_vector.h`
Purpose: aligned, trivially-copyable-only dynamic array with uninitialized growth semantics. It offers `CreateWithCapacity`, `CreateWithSize`, `push_back`, bulk append, `pop_back`, indexed access, `resize`, `shrink_to_fit`, iterators, and a 1.5x growth policy rounded up to `kCapacityMultiple` (64). Storage is a `Slab<T>`, and resizing/growth uses `memcpy` rather than element construction.

Dependencies: logging, utility alignment helper, compiler macros, and `Slab`. Integration role: core storage primitive for interpreter/dataframe utilities where `std::vector` initialization overhead or alignment guarantees are undesirable. Risks: only safe for trivially copyable/destructible types; `CreateWithSize` and growing `resize` leave new elements uninitialized, so callers must fully populate before read. Study notes: capacity alignment is a deliberate performance choice and explains why many higher-level buffers round up in large chunks.

## `sources/perfetto/src/trace_processor/core/util/flex_vector_unittest.cc`
Purpose: tests `FlexVector` API and growth behavior. It verifies default construction, push-back correctness, automatic capacity growth/minimum growth floor, large growth across many reallocations, support for multiple trivial types, iteration, `data()` access, and `resize` semantics.

Dependencies: `flex_vector.h` and gtest/gmock. Integration role: protects assumptions relied on by `BitVector`, dataframe storage, and interpreter helper buffers. Risks: tests do not validate uninitialized memory hazards directly, so callers still need discipline. Study notes: the tests confirm growth is at least 64 elements and capacity is not a tight fit.

## `sources/perfetto/src/trace_processor/core/util/range.h`
Purpose: tiny half-open range type for row/index intervals. `Range` contains `b`, `e`, plus `size()` and `empty()` helpers.

Dependencies are minimal. Integration role: this is a common register/dataflow type in the interpreter and tree transformer, often representing dense row sets more cheaply than explicit spans. Risks: no invariant enforcement (`b <= e`) is built in. Study notes: many bytecodes treat `Range` as mutable filter state, so half-open semantics are assumed everywhere.

## `sources/perfetto/src/trace_processor/core/util/slab.h`
Purpose: aligned owning block for trivially constructible/destructible elements. `Slab<T>::Alloc` returns aligned storage; the type is move-only and exposes raw pointer access, size, iterators, and indexed access.

Dependencies: aligned allocation utilities and compiler macros. Integration role: foundational buffer abstraction underneath `FlexVector`, tree column storage, register payloads, and prefix-popcount caches. Risks: no bounds checks except whatever callers add; data is uninitialized after allocation. Study notes: this is effectively the repo’s primitive for “plain old aligned heap memory with size metadata”.

## `sources/perfetto/src/trace_processor/core/util/slab_unittest.cc`
Purpose: basic correctness tests for `Slab`. It verifies default state, allocation size/pointer, element access, move construction/assignment, iteration, and compatibility with larger trivial structs.

Dependencies: `slab.h` and gtest/gmock. Integration role: low-level regression coverage for a ubiquitous memory wrapper. Risks: tests do not check alignment explicitly, though the type’s reason for existence is aligned allocation. Study notes: because `Slab` is intentionally minimal, the tests are correspondingly focused on move/ownership and basic access behavior.
