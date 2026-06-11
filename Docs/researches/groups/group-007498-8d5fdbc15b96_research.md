## `sources/perfetto/src/trace_processor/core/dataframe/cursor.h`
- Purpose: defines the templated execution cursor over dataframe query results. It binds a compiled `QueryPlanImpl` to concrete column/index storage and exposes row iteration plus runtime-typed cell reads.
- Important symbols: `CellCallback` is the visitor interface for returned cell types; `Cursor<FilterValueFetcherImpl>` owns an `interpreter::Interpreter`, execution params, output-column offset mapping, cached storage pointers, and `pos_/end_` result iterators.
- Dependencies: `QueryPlanImpl`, dataframe `Column`/`Index`/`Storage` types, `StringPool`, and interpreter register/value APIs.
- Integration role: `Initialize` materializes plan register initializers from live columns/indexes, caches raw storage pointers, and later `Cell` decodes output row slots back into typed values, including string lookup through `StringPool`.
- Risks: `RowIndex()`/`Next()` assume `Execute` already populated `pos_`; `Cell` trusts `col_to_output_offset_` and storage type tags; nulls are encoded as `UINT32_MAX` in output slots for nullable columns; cached storage pointers can be invalidated by dataframe mutations/reallocation.
- Study notes: output rows are not direct values but per-column storage indices, with nullable columns potentially using translated indices distinct from table row indices.

## `sources/perfetto/src/trace_processor/core/dataframe/cursor_impl.h`
- Purpose: out-of-line implementation of `Cursor::Execute`.
- Important symbols: `Execute(FilterValueFetcherImpl&)` runs the interpreter, reads the `Span<uint32_t>` from `params_.output_register`, and sets `pos_`/`end_`.
- Dependencies: `bytecode_interpreter_impl.h` provides the interpreter execution machinery; `Span<uint32_t>` is the result-register type.
- Integration role: this is the bridge from compiled bytecode execution to cursor iteration state.
- Risks: assumes the plan’s output register really holds a `Span<uint32_t>`; cursor correctness depends on `output_per_row` and output layout having been planned consistently.
- Study notes: all iteration semantics in `cursor.h` depend on this span, so output materialization strategy in query planning directly shapes cursor behavior.

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe.cc`
- Purpose: implements dataframe construction, lifecycle, index management, row selection, plan wrapping, and memory-finalization behavior.
- Important symbols: `GatherInPlace`/`GatherBitsInPlace` support in-place row compaction; `PlanQuery` delegates to `QueryPlanBuilder`; `BuildIndex` uses `TypedCursor` over sorted output to derive a permutation; `Finalize` shrinks storage/null vectors; `HorizontalConcat` merges finalized tables while rebuilding `_auto_id`; `SelectRows` destructively filters a finalized dataframe by sorted unique indices.
- Dependencies: `StringPool`, `QueryPlanBuilder`, `TypedCursor`, `BitVector`, status utilities, and storage/nullability types.
- Integration role: central owner of columns/indexes and the source of query-planning inputs. It also maintains mutation counters so external cursor/cache users can detect invalidation.
- Risks: `SelectRows` requires sorted duplicate-free indices and mutates moved-from dataframe state in place; `Finalize` may reallocate storage, so stale external pointers become unsafe; `HorizontalConcat` trusts both inputs share compatible string-pool semantics and row counts; `Clear`/`Finalize` rely on exhaustive storage/nullability switches and `PERFETTO_FATAL` on unknown variants.
- Study notes: nullable sparse columns with `SparseNullWithPopcountAlways` rebuild prefix popcounts after row selection, while `SparseNullWithPopcountUntilFinalization` expects the prefix cache to be empty post-selection.

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe.h`
- Purpose: declares the columnar dataframe abstraction, typed mutation/access APIs, query planning entrypoints, and the nested public `QueryPlan` wrapper.
- Important symbols: `Dataframe::QueryPlan` exposes serialize/deserialize/testing/estimate helpers; `InsertUnchecked`, `GetCellUnchecked`, `SetCellUnchecked`, and runtime `GetCell` provide typed and dynamic access; `PrepareCursor` binds a compiled plan to a `Cursor`; private helpers encode null-handling and storage access logic.
- Dependencies: dataframe specs/types, cursor, query plan, `StringPool`, `BitVector`, and Perfetto status/logging primitives.
- Integration role: this is the public API surface tying together data storage, mutation, planning, and execution. It also exposes legacy hooks (`GetNullabilityLegacy`, `SetCellUncheckedLegacy`, `IndexOfColumnLegacy`) for older call sites.
- Risks: many APIs are intentionally unchecked or DCHECK-only and rely on caller-supplied typed specs matching actual storage; random access on plain `SparseNull` is forbidden and can fatal; `SetCellUncheckedInternal` for sparse-null columns uses `memmove` and manual prefix-popcount maintenance, so correctness depends on tight invariants; `cols_used_bitmap` is only 64 bits, limiting direct per-column selection encoding.
- Study notes: string nulls have a dual legacy representation (`std::nullopt` and `StringPool::Id::Null()`), and this file explicitly normalizes on write plus DCHECKs on read to preserve internal consistency.

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe_register_cache.h`
- Purpose: caches bytecode register allocations keyed by register-kind plus pointer identity.
- Important symbols: `DataframeRegisterCache`, `CachedRegister<T>`, and internal `CacheKey { reg_type, ptr }` with `PerfettoHashValue`.
- Dependencies: `interpreter::BytecodeBuilder`, typed register handles, `FlatHashMapV2`, Murmur hashing.
- Integration role: used by query planning to reuse the same register for repeated references to the same column storage, null bitvector, specialized storage, or index permutation.
- Risks: cache identity is raw-pointer-based, so it assumes stable object addresses during plan building and that `(reg_type, ptr)` uniquely distinguishes register semantics; misuse across mutated/rebound objects could alias wrong register initializations.
- Study notes: the explicit `reg_type` discriminator prevents collisions when the same column pointer is used for different logical register views.

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe_test_utils.h`
- Purpose: helper types for dataframe/cursor tests.
- Important symbols: `TestRowFetcher` is a minimal `ValueFetcher` backed by a `std::variant` row; `ValueVerifier` implements `CellCallback` and records visited cells; `VerifyData`, `Row`, and `Rows` provide compact expectations.
- Dependencies: cursor, cursor impl, dataframe, specs, gtest/gmock, `NullTermStringView`.
- Integration role: supports end-to-end verification of planned queries and cursor cell decoding without requiring production fetcher implementations.
- Risks: `TestRowFetcher` only supports null/int64/double/string and fatals for iterator-style methods or blob values; `VerifyData` assumes the bitmap-selected column order matches cursor output order and that expected rows fully exhaust cursor results.
- Study notes: tests intentionally instantiate `Cursor<TestRowFetcher>` directly, which exercises `PrepareCursor` plus runtime `Cell` decoding rather than only typed cursor helpers.

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe_unittest.cc`
- Purpose: broad unit coverage for query-plan bytecode generation, dataframe mutation semantics, sparse-null edge cases, cursor behavior, indexing, output layout, sort/distinct/limit planning, and concatenation/selection helpers.
- Important symbols: `DataframeBytecodeTest` formats bytecode and compares against whitespace-normalized golden strings; many tests assert exact opcode sequences for filter/sort/null/index/output strategies; runtime tests cover `Insert`, `GetCellUnchecked`, `SetCellUnchecked`, `TypedCursor`, `IN` filters with/without indexes, estimate fields, `HorizontalConcat`, and `SelectRows`.
- Dependencies: dataframe core headers, adhoc builder, typed cursor, query plan, string pool, regex/string utils, gtest/gmock.
- Integration role: this file is the visible executable spec for planner behavior. The golden bytecode tests document intended optimization choices and output-materialization rules better than comments alone.
- Risks: tests are tightly coupled to exact opcode order/register numbering, so legitimate planner refactors may require wide golden churn; many behaviors are only DCHECK/fatal guarded, so release-vs-debug coverage may differ.
- Study notes: especially useful cases are sparse-null translation, index-backed `IN` correctness/non-corruption regression tests, and sort/min-max optimization boundaries.

## `sources/perfetto/src/trace_processor/core/dataframe/query_plan.cc`
- Purpose: implements query plan construction, register initialization mapping, filter ordering, index selection, output layout planning, cost/row-count estimation, and many planner optimizations.
- Important symbols: `FilterPreference`, `GetSortedFilterArgs`, `GetBestIndexForFilterSpecs`, `QueryPlanBuilder::Build`, `Filter`, `Distinct`, `Sort`, `MinMax`, `Output`, `IndexConstraints`, `TrySortedConstraint`, `EnsureIndicesAreInSlab`, `AddRawOpcode`, and `QueryPlanImpl::GetRegisterInitValue`.
- Dependencies: dataframe storage/index metadata, `DataframeRegisterCache`, interpreter bytecode builder/opcode families/register/value types, `BitVector`, `Range`, `Span`, `Slab`, status helpers.
- Integration role: this is the planner core. It turns dataframe metadata plus `FilterSpec`/`DistinctSpec`/`SortSpec`/`LimitSpec`/`cols_used` into executable interpreter bytecode and execution metadata consumed by cursors or other executors.
- Risks: planner behavior depends on many metadata invariants such as correct `sort_state`, `duplicate_state`, specialized storage availability, and nullability semantics; output-column selection compresses all column indices `>=64` onto bit 63; serialized plans embed register init assumptions that must match runtime structures; scratch-register lifecycle and in-place span rewrites are subtle.
- Study notes: key design pattern is “range until forced to materialize.” The planner preserves a cheap `Range` as long as possible, only allocating slabs/spans when needed for non-contiguous operations, sorting, distinct, null translation, or output packing.

## `sources/perfetto/src/trace_processor/core/dataframe/query_plan.h`
- Purpose: declares the serialized executable query-plan representation and the internal builder API.
- Important symbols: `RegisterInit` describes deferred runtime register binding; `QueryPlanImpl::ExecutionParams` stores cost, register count, filter count, output register, row estimates, and output stride; `QueryPlanImpl::Serialize/Deserialize` encode/decode the plan as Base64; `QueryPlanBuilder` exposes static `Build` and numerous private planner helpers plus `IndicesReg`.
- Dependencies: dataframe types/specs/register cache, interpreter bytecode/register/type APIs, `BitVector`, `Range`, `Slab`, `Span`, base64 utilities.
- Integration role: provides the contract between plan generation and execution. Plans are self-contained bytecode bundles plus enough metadata to bind live storage later.
- Risks: serialization is raw-memory-based over trivially copyable structs and bytecode vectors, so layout/ABI drift is a compatibility hazard across versions/build settings; deserialization trusts payload structure and uses `size_t`, which is platform-width-sensitive; `ExecutionParams` size is asserted to `32`, so field/layout changes are brittle by design.
- Study notes: `col_to_output_offset` and `output_per_row` are the crucial pieces that explain how cursor output rows encode multiple logical columns using one base row index plus per-nullable-column translated slots.

## `sources/perfetto/src/trace_processor/core/dataframe/runtime_dataframe_builder.h`
- Purpose: lightweight runtime-facing builder that ingests rows from a `ValueFetcher`-like source and forwards them to `AdhocDataframeBuilder`.
- Important symbols: `RuntimeDataframeBuilder`, `Options`, templated `AddRow`, `Build`, `BuildRaw`, and `status`.
- Dependencies: `AdhocDataframeBuilder`, `Dataframe`, `StringPool`, dataframe specs, status utilities.
- Integration role: adapter layer for row-by-row construction when schema is only known by column names and row fetcher behavior at runtime. It interns strings through the shared `StringPool` and maps fetcher types to builder pushes/nulls.
- Risks: only supports int64/double/string/null and fatals on `kBytes`; type consistency enforcement is delegated to `AdhocDataframeBuilder`, so a failed `AddRow` leaves the builder in error state and further use is invalid; field name `coulumn_count_` is misspelled but functionally harmless.
- Study notes: although the class comment describes type inference and optimization, this header’s visible implementation is mostly a thin wrapper; the real storage-type/nullability/sort-state decisions happen inside `AdhocDataframeBuilder::Build()`.
