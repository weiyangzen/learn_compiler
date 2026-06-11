## `sources/perfetto/src/trace_processor/trace_summary/summary_integrationtest.cc`
- Purpose: integration tests for `Summarize(...)` over trace-summary specs, mostly validating textproto expansion, bundle formation, interned dimensions, query transforms, and output compression behavior.
- Important symbols: `TraceSummaryTest`, `RunSummarize`, `RunSummarizeBinary`, custom matchers `EqualsIgnoringWhitespace` and `HasSubstrIgnoringWhitespace`; test fixtures create a `TraceProcessor`, call `NotifyEndOfFile()`, and load `kTraceSummaryDescriptor` into `DescriptorPool`.
- Dependencies/integration: exercises `summary.h`, descriptor loading, `TraceProcessor`, textproto spec parsing, grouping/query semantics, and optional zlib compression via `TraceSummaryOutputSpec`.
- Risks/study notes: coverage is broad on spec semantics but mostly string-matches serialized output, so ordering/format changes can break tests; key behavioral contracts visible here are duplicate-dimension enforcement, template expansion from `inner_query_id`, auto-bundling rules, null-row skipping, interned-dimension pruning, transform-aware `sql.column_names`, and zlib feature-gated behavior.

## `sources/perfetto/src/trace_processor/types/BUILD.gn`
- Purpose: GN target definition for the `types` source set and its unit tests.
- Important configuration: `source_set("types")` includes low-level type helpers (`destructible`, `gfp_flags`, `task_state`, `trace_processor_context`, `variadic`, `version_number`, etc.); `source_set("unittests")` only builds `task_state_unittests.cc`.
- Dependencies: `default_deps`, public Perfetto base/trace_processor headers, local `containers`, generated `tables_python`, and `util:trace_type`.
- Integration/risk: this target is a foundational dependency bucket; adding deps here broadens rebuild/link surface for much of trace processor.

## `sources/perfetto/src/trace_processor/types/destructible.cc`
- Purpose: out-of-line virtual destructor definition for `Destructible`.
- Important symbols: `Destructible::~Destructible() = default;`.
- Dependencies/integration: pairs with the header so incomplete-type holders in `TraceProcessorContext` can delete subclass instances polymorphically.
- Risks/study notes: trivial implementation, but the out-of-line destructor is likely deliberate for binary size / vtable emission control.

## `sources/perfetto/src/trace_processor/types/destructible.h`
- Purpose: tiny polymorphic base used when the context must own tracker-like objects without depending on their concrete type.
- Important symbols: `class Destructible { virtual ~Destructible(); }`.
- Dependencies/integration: referenced by `TraceProcessorContext` for storage-minimal / storage-full splits; comments explicitly say some trackers are only available in fuller builds.
- Risks/study notes: this is a type-erasure/lifetime tool only; all typed access must happen through subclass-specific helpers elsewhere.

## `sources/perfetto/src/trace_processor/types/gfp_flags.cc`
- Purpose: converts Linux GFP allocation flag bitmasks into human-readable strings with kernel-version-sensitive decoding.
- Important symbols: version tables `v3_4`, `v3_10`, `v4_4`, `v4_14`; `GetBitmaskVersion`; `WriteGfpFlag`.
- Dependencies/integration: uses `VersionNumber` and `base::DynamicStringWriter`; intended for ftrace event decoding/display.
- Risks/study notes: comments admit decoding before 3.4 and after 4.14 may be inaccurate; table order matters because parsing greedily strips composite masks before leftovers are appended as hex.

## `sources/perfetto/src/trace_processor/types/gfp_flags.h`
- Purpose: declaration for GFP flag rendering.
- Important symbols: `WriteGfpFlag(uint64_t, std::optional<VersionNumber>, base::DynamicStringWriter*)`.
- Dependencies: Perfetto dynamic string writer and `version_number.h`.
- Integration/risk: caller must provide the right kernel version or accept fallback-to-default decoding; output is presentation-oriented, not round-trippable.

## `sources/perfetto/src/trace_processor/types/softirq_action.h`
- Purpose: compile-time lookup table of Linux softirq action names.
- Important symbols: `kActionNames[] = {"HI", "TIMER", ... , "RCU"}`.
- Dependencies/integration: header-only constant likely used by ftrace decoders or UI-friendly formatting.
- Risks/study notes: fixed array implies index-to-name contract; no bounds helper is provided here.

## `sources/perfetto/src/trace_processor/types/task_state.cc`
- Purpose: kernel-version-aware decoding/encoding of Linux `sched_switch.prev_state` plus systrace text parsing.
- Important symbols: factory methods `FromRawPrevState`, `FromSystrace`, `FromParsedFlags`; version-aware constructor; `ToString`; `ToRawStateOnlyForSystraceConversions`.
- Dependencies/integration: relies on `VersionNumber`, `PERFETTO_DCHECK`, and the flag model defined in the header; bridges raw ftrace numbers, normalized parsed flags, and systrace text.
- Risks/study notes: logic intentionally guesses old kernels as 4.4; 4.14 handling depends on an assumed bugfix; `kIdle` is synthetic and normalized from raw combinations; invalid future flag layouts intentionally trip debug checks / mark state invalid.

## `sources/perfetto/src/trace_processor/types/task_state.h`
- Purpose: declares `TaskState`, a normalized representation for scheduler task states across incompatible kernel raw bit layouts.
- Important symbols: `ParsedFlag` enum, `TaskStateStr`, factories, `ToString`, `ToRawStateOnlyForSystraceConversions`, `ParsedForTesting`.
- Dependencies/integration: key abstraction for sched/ftrace decoding; comments document handled kernel ranges `[4.14, ...)`, `[4.8,4.14)`, and older assumed-as-4.4.
- Risks/study notes: numeric enum values are explicitly internal and must not be confused with raw kernel bitmasks.

## `sources/perfetto/src/trace_processor/types/task_state_unittests.cc`
- Purpose: unit tests for version-dependent `TaskState` decoding and systrace round-tripping.
- Important symbols: tests for default 4.4 behavior, 4.8, 4.14, preemption-bit migration, `FromParsedFlags`, and systrace conversions.
- Dependencies/integration: depends only on `task_state.h` and gtest; serves as executable spec for version thresholds and output strings.
- Risks/study notes: tests cover happy-path mappings well but do not probe invalid inputs or future kernel deviations.

## `sources/perfetto/src/trace_processor/types/tcp_state.h`
- Purpose: collects socket-family/protocol constants and TCP state enumerants/string names.
- Important symbols: `kAfNet`, `kAfNet6`, `kIpprotoTcp`, `kEthPIp`, TCP state enum, `kTcpStateNames[]`.
- Dependencies/integration: header-only kernel/UAPI constant mirror for network trace decoding.
- Risks/study notes: string table is positional; enum values are assumed to match kernel headers noted in comments.

## `sources/perfetto/src/trace_processor/types/trace_processor_context.h`
- Purpose: central ownership/state graph for trace processing, partitioned into global, per-trace, per-machine, and per-trace-and-machine resources.
- Important symbols: `TraceProcessorContext`, pointer aliases built on `TraceProcessorContextPtr`, `CreateRootContext`, `DestroyParsingState`, forking methods, nested `ForkedContextState`, and many tracker/storage members.
- Dependencies/integration: forward-declares most of trace processor internals; uses generated table IDs, `Destructible`, and `trace_processor_context_ptr.h` to support mixed ownership and build-time type elision.
- Risks/study notes: comments admit some state is miscategorized; many members are stored as `Destructible` placeholders, so correctness depends on external typed `GetOrCreate` patterns and careful lifetime/fork semantics.

## `sources/perfetto/src/trace_processor/types/trace_processor_context_ptr.h`
- Purpose: small ownership shim for `TraceProcessorContext` fields that are root-owned in one context and non-owning/shared in forked contexts.
- Important symbols: `TraceProcessorContextPtr<T>`, `MakeRoot`, `Fork`, assignment from `unique_ptr`, `reset`, pointer-like operators.
- Dependencies/integration: used pervasively by `TraceProcessorContext` to avoid duplicating ownership logic across root/forked contexts.
- Risks/study notes: `Fork()` is shallow and intentionally non-owning; misuse can produce dangling pointers if root lifetime assumptions break.

## `sources/perfetto/src/trace_processor/types/variadic.h`
- Purpose: tagged union for trace argument values with more precision than SQLite’s native typing.
- Important symbols: `Variadic::Type`, factories `Integer/UnsignedInteger/String/Real/Pointer/Boolean/Json/Null`, `kTypeNames`, equality operator.
- Dependencies/integration: depends on `StringPool::Id`; used for args and JSON export paths where uint/pointer/json distinctions matter.
- Risks/study notes: manual tagged union means callers must respect `type`; equality for doubles uses `std::equal_to<double>()`, so exact bitwise-style comparison semantics apply.

## `sources/perfetto/src/trace_processor/types/version_number.h`
- Purpose: tiny comparable `{major, minor}` kernel/software version struct.
- Important symbols: `VersionNumber`, `operator==`, `<`, `>=`.
- Dependencies/integration: used by `task_state` and `gfp_flags` to choose version-specific decoding behavior.
- Risks/study notes: no patch component; comparison granularity is intentionally coarse.

## `sources/perfetto/src/trace_processor/util/BUILD.gn`
- Purpose: large GN manifest for trace-processor utility libraries, tests, and optional feature-gated components.
- Important configuration: defines many `source_set`s (`gzip`, `descriptors`, `proto_to_args_parser`, `zip_reader`, `args_utils`, `profile_builder`, `trace_type`, etc.), with conditional blocks for zlib, SQLite, benchmarks, and standalone builds.
- Dependencies/integration: this is the wiring hub for many reusable utility layers spanning JSON, proto descriptors, blob/zip/gzip, profiling, SQL helpers, and test targets.
- Risks/study notes: comments explicitly discourage adding new trace-processor deps outside this directory for certain parsing logic; build flags materially change available targets and test coverage.

## `sources/perfetto/src/trace_processor/util/annotated_callsites.cc`
- Purpose: annotates stack-profile callsites, especially Android ART/JNI frames, using parent-state propagation and mapping classification.
- Important symbols: `AnnotatedCallsites::GetState`, `Get`, `GetMapType`, `ClassifyMap`; FSM states `kInitial/kEraseLibart/kKeepNext`; JNI trampoline handling via `"art_jni_trampoline"`.
- Dependencies/integration: depends on `TraceProcessorContext`, trace storage tables, string pool, mapping/frame tables; feeds higher-level profiler views with semantic annotations like interpreted/JIT/AOT/common-frame.
- Risks/study notes: heuristics are naming/path based (`/memfd:jit-cache`, `.dex`, `.apk`, `libart.so`, interpreter symbol prefixes), so platform naming changes can silently affect classification.

## `sources/perfetto/src/trace_processor/util/annotated_callsites.h`
- Purpose: interface and cached state for callsite annotation.
- Important symbols: `CallsiteAnnotation` enum, `AnnotatedCallsites`, internal `MapType` and FSM `State`, caches `map_types_` and `states_`.
- Dependencies/integration: header couples profiler tables/storage concepts with a context-backed classifier.
- Risks/study notes: annotation is path-dependent on parent callsites, not purely local to the current frame.

## `sources/perfetto/src/trace_processor/util/args_utils.cc`
- Purpose: builds reusable hierarchical arg trees (`ArgSet`) from flattened dotted/bracketed keys like `foo.bar[0].baz`.
- Important symbols: `ArgNode` constructors/factories, `AppendOrGet`, `AddOrGet`, `Clear`; `ArgSet::AppendArg`.
- Dependencies/integration: uses `Variadic`, `NullTermStringView`, `base::StringSplitter`, `StringViewToUInt32`, and `FlatHashMap`; likely shared by JSON/arg export or structured arg manipulation code.
- Risks/study notes: insertion fails if an existing path segment’s container kind conflicts with the requested shape; array indices are parsed from text and assumed to be well-formed because upstream generated them.

## `sources/perfetto/src/trace_processor/util/args_utils.h`
- Purpose: declarations for `ArgNode`, `ArgSet`, `ArgExtractor`, and inline helpers to read `Variadic` values from `ArgTable`.
- Important symbols: `ArgNode::Type`, `ArgSet::root/AppendArg/Clear`, `ArgExtractor` with reusable filtered cursor, overloaded `GetArgValue`.
- Dependencies/integration: ties together metadata tables, dataframe filtering, storage, string pool null IDs, and `Variadic`.
- Risks/study notes: `ArgExtractor::Get` returns `uint32_t::max()` as sentinel rather than optional; `GetArgValue` trusts `storage.GetVariadicTypeForId(...)` and column presence/layout.

## `sources/perfetto/src/trace_processor/util/build_id.cc`
- Purpose: converts module/build IDs between raw bytes and hex-like textual forms, including a Chrome-specific workaround.
- Important symbols: local `HexToBinary` helpers, `IsHexModuleId`, `BuildId::FromHex`, `BuildId::ToHex`.
- Dependencies/integration: uses `base::StringView`, `base::ToHex`, logging checks; likely used in symbolization/profiling tables.
- Risks/study notes: `IsHexModuleId` is a size-33 heuristic, explicitly labeled a workaround for Chrome module IDs; malformed hex triggers `PERFETTO_CHECK(false)` in `HexToBinary(char)`.

## `sources/perfetto/src/trace_processor/util/build_id.h`
- Purpose: value type representing executable/module identifiers independent of storage format.
- Important symbols: `BuildId`, `FromHex`, `FromRaw` overloads, `ToHex`, ordering/equality, `PerfettoHashValue`, `std::hash` specialization.
- Dependencies/integration: designed for table/string-id plumbing and hashed containers.
- Risks/study notes: raw representation is opaque bytes in `std::string`; callers must choose the correct constructor to avoid double-hex encoding.

## `sources/perfetto/src/trace_processor/util/bump_allocator.cc`
- Purpose: implementation of a chunked bump allocator with explicit free accounting and ASAN poisoning/unpoisoning.
- Important symbols: local `Allocate`, `Alloc`, `Free`, `GetPointer`, `EraseFrontFreeChunks`, `PastTheEndId`, `TryAllocInLastChunk`.
- Dependencies/integration: uses `base::AlignedAlloc`, `AlignedUniquePtr`, `CircularQueue`, ASAN macros, and runtime checks; useful where stable compact allocation IDs are preferable to raw pointers.
- Risks/study notes: destructor `CHECK`s on leaks; allocation size must be 8-byte aligned and within one chunk; freeing only decrements counters, so reclamation requires `EraseFrontFreeChunks()`.

## `sources/perfetto/src/trace_processor/util/bump_allocator.h`
- Purpose: public API and invariants for the bump allocator.
- Important symbols: constants `kChunkSize`, `kAllocLimit`, bit layout of `AllocId`, `Alloc/Free/GetPointer/EraseFrontFreeChunks/PastTheEndId`.
- Dependencies/integration: depends on `CircularQueue`, alignment helpers, and logging.
- Risks/study notes: serialized `AllocId` encoding is ABI-relevant inside the component; comments stress total 4GB limit, non-idempotent `Free`, and strict alignment/size preconditions.

## `sources/perfetto/src/trace_processor/util/bump_allocator_unittest.cc`
- Purpose: unit tests for bump allocator correctness, accounting, and chunk-front erasure semantics.
- Important symbols: helper `AllocateWriteReadAndFree`, tests for smoke, arbitrary erase timing, `PastTheEndId`, accounting, reuse after erase, and randomized stress.
- Dependencies/integration: validates API invariants through memory round-trips instead of internal inspection only.
- Risks/study notes: stress test random sizes are multiples of 8 due to generation formula; tests do not cover misuse cases like double-free or oversize allocs.

## `sources/perfetto/src/trace_processor/util/clock_synchronizer.cc`
- Purpose: core implementation for cross-clock timestamp synchronization via snapshots, graph pathfinding, monotonicity checks, and small-path caching.
- Important symbols: `ClockId::ToString`, `ClockSynchronizer::AddSnapshot`, `ConvertSlowpath`, `FindPath`, `GetClock`; snapshot hashes and per-domain snapshot vectors drive conversion.
- Dependencies/integration: relies on `TraceTimeState`, `ClockSynchronizerListener`, flat hash/Murmur hash, ordered graph structures, and builtin clock semantics.
- Risks/study notes: non-monotonic non-trace clocks are downgraded to target-only by removing outgoing edges; conversion cache mutates incremental source domains via `ToNs`, so statefulness matters; BFS path length is capped at 4 hops.

## `sources/perfetto/src/trace_processor/util/clock_synchronizer.h`
- Purpose: declares the clock sync model, data types, listener interface, and conversion API.
- Important symbols: `ClockId`, `Clock`, `ClockTimestamp`, `ClockSyncErrorType`, `TraceTimeState`, `ClockSynchronizerListener`, `ClockSynchronizer`; internal structs `ClockPath`, `ClockSnapshots`, `ClockDomain`, `CachedClockPath`.
- Dependencies/integration: pulls in builtin clock proto definitions and multiple Perfetto utility containers; forms the main timestamp-domain conversion engine for trace processing.
- Risks/study notes: sequence clocks are identified by raw IDs `[64,128)` and must be converted to globalized `ClockId`s before snapshot insertion; cache is fixed-size and randomized on eviction.

## `sources/perfetto/src/trace_processor/util/deobfuscation/BUILD.gn`
- Purpose: GN definitions for the deobfuscation component and its tests.
- Important configuration: `perfetto_component("deobfuscator")` builds `deobfuscator.cc/h`; `perfetto_unittest_source_set("unittests")` builds `deobfuscator_unittest.cc`.
- Dependencies/integration: links base, profiling/trace protos, and protozero; the component boundary suggests reuse outside trace processor proper.
- Risks/study notes: componentization implies API stability pressure around mapping parsing and emitted packet format.

## `sources/perfetto/src/trace_processor/util/deobfuscation/deobfuscator.cc`
- Purpose: parses Proguard/R8 maps, models obfuscated classes/members, detects some inline-chain cases, and emits deobfuscation trace packets.
- Important symbols: `ParseClass`, `ParseMember`, `ParseLineRange`, `FlattenClasses`, `ObfuscatedClass::deobfuscated_methods`, `ProguardParser::{AddLine,AddLines}`, `MakeDeobfuscationPackets`, `ReadProguardMapsToDeobfuscationPackets`, `GetPerfettoProguardMapPath`.
- Dependencies/integration: uses file I/O, string splitting, protozero heap buffering, and profiling/trace packet protos; converts external mapping text into in-trace `deobfuscation_mapping` packets.
- Risks/study notes: parser is intentionally strict and returns false/Status on many format deviations; inline-chain collapse is heuristic and line-range-driven; duplicate obfuscated class names are rejected, so some aggressive class-merging representations must instead use qualified method names.

## `sources/perfetto/src/trace_processor/util/deobfuscation/deobfuscator.h`
- Purpose: public declarations for Proguard/R8 deobfuscation parsing and packet generation.
- Important symbols: `MethodMapping`, `ObfuscatedClass`, `ProguardParser`, `ProguardMap`, `MakeDeobfuscationPackets`, `GetPerfettoProguardMapPath`, `ReadProguardMapsToDeobfuscationPackets`.
- Dependencies/integration: defines the in-memory mapping model used by the `.cc` implementation and tests.
- Risks/study notes: method mappings preserve optional line metadata for R8 inline support; `deobfuscated_methods()` intentionally collapses richer mapping detail to one string per obfuscated method name.

## `sources/perfetto/src/trace_processor/util/deobfuscation/deobfuscator_unittest.cc`
- Purpose: executable spec for Proguard/R8 parser behavior, including ambiguity handling and multiple R8 retrace compatibility scenarios.
- Important symbols: custom `operator==` for `ObfuscatedClass`; tests for class/member parsing, duplicate detection, comments/blank lines, inline positions, class merging, overloads, and qualified method names.
- Dependencies/integration: validates that `deobfuscated_methods()` output matches expected flattening/collapse rules.
- Risks/study notes: tests show an important limitation/choice: duplicate obfuscated class mappings are rejected, so horizontal class merging is only supported when methods carry fully qualified original-class names.

## `sources/perfetto/src/trace_processor/util/descriptors.cc`
- Purpose: descriptor-pool loader/resolver for protobuf descriptor sets, including nested messages/enums, extension fields, short-type resolution, structural compatibility checks, and uninterpreted option resolution.
- Important symbols: `CreateFieldFromDecoder`, `CheckExtensionField`, `AreFieldDescriptorsCompatible`, `AreEnumValuesCompatible`, `DescriptorPool::{ResolveShortType,DescriptorsStructurallyEqual,AddExtensionField,AddNestedProtoDescriptors,AddEnumProtoDescriptors,AddFromFileDescriptorSet,ResolveUninterpretedOption,SerializeAsDescriptorSet}`, plus `ProtoDescriptor` and `FieldDescriptor` constructors.
- Dependencies/integration: relies heavily on protozero decoders and descriptor protos; this is core infrastructure for any feature loading protobuf schemas at runtime, including the trace summary tests in this work item.
- Risks/study notes: merge logic allows additive schema evolution but guards against conflicting redefinitions; structural-equality checking handles recursive message graphs via canonical pair tracking; option resolution assumes single-segment uninterpreted option names and will fail on more complex option paths.
