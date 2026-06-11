## `sources/perfetto/src/trace_processor/importers/common/gpu_tracker.cc`
Implements GPU table interning plus flow correlation between CPU-side track-event slices, GPU render-stage slices, and wait/termination slices. Key symbols: `GetOrCreateGpu`, `SetGpuInfo`, and the four `Add*` methods; metadata lands in `GpuTable`, strings are interned in storage, and flows are emitted through `FlowTracker`. Integration role is importer-side stitching of GPU event IDs into queryable entities and cross-slice edges; risk is unbounded per-`event_id` vectors/maps because no cleanup is visible, plus late/out-of-order arrivals can create many flows. Study note: event IDs are the join key, and correlation is intentionally symmetric for “seen before” and “seen later” cases.

## `sources/perfetto/src/trace_processor/importers/common/gpu_tracker.h`
Declares a small stateful tracker around GPU identity and event-to-slice correlation. Important members are the per-machine `gpu_ids_` cache and four `FlatHashMap`s keyed by `event_id`; dependencies are `TraceStorage`, `GpuTable`, and `TraceProcessorContext`. Integration-wise this is importer infrastructure, not query logic; risk is memory growth from never-pruned maps and implicit reliance on a single current machine context. Study note: comments clearly define the semantic difference between submission, render stage, wait, and event-wait edges.

## `sources/perfetto/src/trace_processor/importers/common/import_logs_tracker.cc`
Implements structured import-time logging: each call increments a stat and inserts a row into `TraceImportLogsTable`, optionally attaching args through a fresh `ArgsTracker`. `RecordTokenizationError`, `RecordParserError`, `RecordCollectionError`, and `RecordAnalysisError` are thin wrappers over `RecordImportLog`, differing only in whether `ts` or `byte_offset` is populated. Integration role is dual-path observability: aggregate counters via `StatsTracker` plus row-level diagnostics in storage. Risk is caller quality: the API accepts arbitrary stat keys and free-form args, so disambiguation depends on disciplined use.

## `sources/perfetto/src/trace_processor/importers/common/import_logs_tracker.h`
Defines the logging contract and intended taxonomy for import failures. Important API detail: `RecordAnalysisError` requires contextual args because it has neither timestamp nor byte offset, and there is a convenience overload for `size_t` byte offsets. Dependencies are light at the header level (`ArgsTracker`, `TraceFileTable::Id`); integration role is standardizing importer error reporting across phases. Study note: the comments are normative guidance, not enforced policy.

## `sources/perfetto/src/trace_processor/importers/common/jit_cache.cc`
Implements a per-VM JIT code cache that stores code blobs in `JitCodeTable`, optional source-location symbols in `SymbolTable`, and creates stack frames lazily when sampled PCs land inside a live JIT range. Key behaviors: `LoadCode` inserts code and tombstones overlapped prior entries via `estimated_delete_ts`, `MoveCode` relocates an existing function range, `InternFrame` resolves to jitted or synthetic “unknown” frames, and `CreateMapping` synthesizes a user mapping when needed. Dependencies include `MappingTracker`, `StackProfileTracker`, `StatsTracker`, `AddressRangeMap`, and base64 encoding for native code persistence. Risks: callers must only move known ranges (`Find` result is assumed valid), overlap handling is destructive by timestamp only, and storing full native code as base64 can inflate memory/storage.

## `sources/perfetto/src/trace_processor/importers/common/jit_cache.h`
Declares the JIT cache abstraction and its nested `JittedFunction`/`FrameKey` state. Important symbols are `SourceLocation`, `LoadCode`, `MoveCode`, `InternFrame`, `CreateMapping`, and the per-function `interned_frames_` map keyed by mapping-plus-relative-PC. Integration role is making moving JIT code compatible with Perfetto’s otherwise static mapping/frame model. Study note: the comments explain why `MappingTracker` delegates frame creation for jitted ranges instead of owning relocation logic itself.

## `sources/perfetto/src/trace_processor/importers/common/legacy_v8_cpu_profile_tracker.cc`
Implements legacy V8/Node CPU profile ingestion by translating raw callsite IDs into interned frames/callsites and then emitting `cpu_profile_stack_sample` rows. Core flow: `SetStartTsForSessionAndPid` initializes session state and a dummy mapping, `AddCallsite` handles both parent-based V8 and child-based DevTools topology, `AddDeltaAndGetTs` reconstructs absolute time, and `AddSample` resolves `utid` then inserts a sample. Dependencies are `ProcessTracker`, `MappingTracker`, `StackProfileTracker`, `TraceSorter::Sink`, and stats for invalid samples. Risks are strict ordering assumptions and mutation of already-inserted child callsites’ parent/depth if children arrive before parents.

## `sources/perfetto/src/trace_processor/importers/common/legacy_v8_cpu_profile_tracker.h`
Declares the legacy V8 profile tracker state keyed by `(session_id, pid)`. Important internals: `State` stores rolling timestamp, raw-to-interned callsite mapping, inferred parents, and a `DummyMemoryMapping*`; the class is also a `TraceSorter::Sink`. Integration role is bridging a non-native profile format into Perfetto’s generic stack-profile tables. Study note: state is per session+pid, so concurrent sessions within one process are intentionally isolated.

## `sources/perfetto/src/trace_processor/importers/common/machine_tracker.cc`
Implements row updates into `MachineTable` for system identity and hardware metadata. `MachineTracker` inserts the machine row in its constructor, then mutates it through setters like `SetMachineInfo`, `SetNumCpus`, and `SetSystemRamBytes`; RAM is additionally normalized via `BytesToGB` using decimal GB and `std::round`. Integration role is central machine-scoped metadata backing many other trackers via `context_->machine_id()`. Risk: GB conversion is intentionally coarse and decimal-based, so it is presentation-oriented rather than exact hardware capacity.

## `sources/perfetto/src/trace_processor/importers/common/machine_tracker.h`
Declares the machine metadata tracker and exposes `machine_id()`. Important configuration surface is minimal: setters directly mirror `MachineTable` columns, and `BytesToGB` is a reusable helper. Integration role is a context-owned singleton-like service for machine-scoped inserts. Study note: unlike `SystemInfoTracker`, this writes durable SQL-visible rows.

## `sources/perfetto/src/trace_processor/importers/common/mapping_tracker.cc`
Implements mapping lifecycle and lookup for kernel, user, dummy, and JIT-delegated mappings. Key behaviors: `CreateKernelMemoryMapping` distinguishes main kernel vs modules, `CreateUserMemoryMapping` trims overlaps and attaches any overlapping `JitCache`, `FindUserMappingForAddress` falls back to synthesizing a JIT mapping if no static mapping exists, and `AddJitRange` retrofits existing user mappings with JIT delegates. Dependencies include `AddressRangeMap`, `VirtualMemoryMapping` subclasses, `JitCache`, and `BuildId` matching. Risks: overlap semantics are destructive and timestamp-free, JIT overlap handling is explicitly TODO, and `FindUserMappingForAddress` can allocate/synthesize on lookup.

## `sources/perfetto/src/trace_processor/importers/common/mapping_tracker.h`
Defines the mapping tracker API and its indexing strategy. Important members are `mappings_by_id_`, `interned_mappings_`, name/build-id reverse index, per-`upid` user range maps, kernel/module maps, and per-`upid` JIT range delegates. Integration role is address-to-mapping resolution for stack profiling and symbolization. Study note: header comments capture an important limitation: “other” mappings exist because some data sources do not provide enough process context.

## `sources/perfetto/src/trace_processor/importers/common/metadata_tracker.cc`
This is a thin adapter from per-context calls to `GlobalMetadataTracker`, always supplying `context_->machine_id()` and `context_->trace_id()`. `SetMetadata`, `AppendMetadata`, `GetMetadata`, and `SetDynamicMetadata` are pure delegation. Integration role is scoping metadata rows to the active machine/trace without repeating IDs at call sites. Risk is minimal; study note: actual storage semantics live entirely in the global tracker.

## `sources/perfetto/src/trace_processor/importers/common/metadata_tracker.h`
Declares the metadata-scoped facade and a local Chrome metadata bundle counter. Important API distinction: fixed-key metadata uses `metadata::KeyId`, while dynamic metadata uses arbitrary interned string keys. Integration role is convenience plus per-context correctness. Study note: `GetMetadata` only supports single-valued types per comment, so callers should not expect list reconstruction here.

## `sources/perfetto/src/trace_processor/importers/common/parser_types.h`
Defines compact transport structs used on sorting/parser hot paths: inline sched payloads, JSON event payload, packet wrappers, ftrace data with optional `raw_ts`, track-event data with up to 8 extra counters, and `LegacyV8CpuProfileEvent`. Important implementation detail is aggressive size control via `alignas(8)` and `static_assert`s; `JsonEvent` also packs many flags into bitfields. Integration role is ABI-like internal data exchange between tokenizers, sorters, and parsers. Risks: sentinel-based fields (`max int64`, zeroed doubles) are subtle, and changing layout/size can regress memory footprint or compatibility with sorter assumptions.

## `sources/perfetto/src/trace_processor/importers/common/process_track_translation_table.cc`
Only defines the constructor, storing a `TraceStorage*`. The behavior is all header-inline, so this file’s integration role is mainly to provide an out-of-line symbol. Risk/study note: no logic lives here.

## `sources/perfetto/src/trace_processor/importers/common/process_track_translation_table.h`
Implements a tiny name-deobfuscation table for process-scoped track names. `TranslateName` returns identity on miss, while `AddNameTranslationRule` interns both raw and translated names into storage. Integration role is feeding deobfuscated names to track creation, notably in `TrackCompressor`. Risk is last-write-wins overwriting of translation rules and no provenance tracking.

## `sources/perfetto/src/trace_processor/importers/common/process_track_translation_table_unittest.cc`
Tests identity-on-miss and correct mapped-name lookup using a standalone `TraceStorage`. Integration role is narrow regression protection for the translation table contract. Study note: tests cover only single-rule behavior, not overwrite or lifetime edge cases.

## `sources/perfetto/src/trace_processor/importers/common/process_tracker.cc`
This is the central PID/TID/UPID/UTID lifecycle tracker. It reserves swapper rows in the constructor, supports thread/process creation and reuse (`StartNewThread`, `StartNewProcess*`, `GetOrCreate*`, `EndThread`), deferred association resolution across incomplete evidence, prioritized thread/process naming, trusted PID mapping, namespace-local PID/TID resolution, and final cleanup via `OnEventsFullyExtracted`. Dependencies span storage tables, `ArgsTracker`, `StatsTracker`, and machine-aware context; risks are inherent complexity around reuse/association ordering, plus post-extraction cleanup makes the tracker state intentionally ephemeral after import. Study note: many branches are about correctness under partial/out-of-order trace evidence, not just simple bookkeeping.

## `sources/perfetto/src/trace_processor/importers/common/process_tracker.h`
Declares the full process/thread tracking API and the priority enums for naming sources. Important design points: one-to-many `tids_` for recycled threads, `pending_assocs_`/`pending_parent_assocs_` for deferred linkage, namespaced PID/TID maps, and explicit swapper accessors. Integration role is foundational for almost every importer that needs process context. Study note: comments explicitly acknowledge historical design debt around multiple active UTIDs per TID.

## `sources/perfetto/src/trace_processor/importers/common/process_tracker_unittest.cc`
Covers core lifecycle scenarios: process/thread creation, no-main-thread variants, PID/TID reuse, process-parent reassignment, metadata/name updates, end-of-life handling, trusted PID mapping, and namespace resolution. Integration role is broad behavioral locking for a highly stateful tracker. Risk/study note: tests validate many happy-path invariants but only lightly exercise failure logging/stats side effects.

## `sources/perfetto/src/trace_processor/importers/common/registered_file_tracker.cc`
Implements registration of external file blobs into `FileTable`, with duplicate-path rejection, content retention, and ELF-specific indexing into `ElfFileTable`. It interns file names, stores `TraceBlob` content indexed by `file_id`, probes binaries with `elf::GetBinaryInfo`, and indexes build IDs for later lookup. Integration role is enabling symbolization or ETM-style binary-aware processing from imported files. Risks: content is retained in memory, duplicate detection is path-string-based only, and malformed/non-ELF files silently skip ELF indexing.

## `sources/perfetto/src/trace_processor/importers/common/registered_file_tracker.h`
Declares file registration plus lookup by build ID and direct content access by `FileTable::Id`. Important state is `files_by_build_id_`, `file_content_`, and `files_by_path_`; `IndexFileType` is declared but unused in visible code, suggesting planned extension. Integration role is a simple file registry owned by import context. Study note: `GetContent` assumes stable ID-to-vector positional correspondence.

## `sources/perfetto/src/trace_processor/importers/common/sched_event_state.h`
Provides a minimal per-CPU pending sched state container. `PendingSchedInfo` keeps the last open sched slice row index and copied `next_*` fields from the preceding `sched_switch`; `GetPendingSchedInfoForCpu` resizes on demand. Integration role is shared transient state for parsers tracking sched-switch continuity. Risk is mostly semantic: callers must interpret `max()` sentinels correctly.

## `sources/perfetto/src/trace_processor/importers/common/sched_event_tracker.cc`
Only defines a defaulted destructor out of line. The actual logic is inline in the header. Integration role is symbol emission only.

## `sources/perfetto/src/trace_processor/importers/common/sched_event_tracker.h`
Defines an inline helper for writing and closing `sched_slice` rows. Core methods are `AddStartSlice`, `ClosePendingSlice`, `GetEndTimestampForPendingSlice`, and `SetEndStateForPendingSlice`; it depends on `CpuTracker` for machine-global CPU IDs and writes directly to `SchedSliceTable`. Integration role is low-overhead sched slice mutation on parser hot paths. Risk is that callers manipulate raw row numbers, so stale indices or double-closes would be easy to misuse.

## `sources/perfetto/src/trace_processor/importers/common/slice_tracker.cc`
Implements the main synchronous slice stack engine for begin/end/scoped events. Important behaviors: names are translated before insert, `StartSlice` sets parent/depth and tracks per-track stacks, `CompleteSlice` matches pending slices by optional name/category, `MaybeCloseStack` repairs or rejects invalid overlap patterns while incrementing stats/import logs, and `FlushPendingSlices` preserves unfinished slices but flushes/translates deferred args. Dependencies include `SliceTranslationTable`, `ArgsTranslationTable`, `ImportLogsTracker`, and `StatsTracker`. Risks are stack-state complexity, pending-duration sentinel semantics, and reliance on post-trace flushing for translated args.

## `sources/perfetto/src/trace_processor/importers/common/slice_tracker.h`
Declares the slice tracker API, typed helpers, legacy unnestable mode, callback hook, and internal stack/arg translation structures. Important configuration: `kPendingDuration = -1`, `TrackInfo` tracks legacy unnestable metadata, and `OnSliceBeginCallback` allows external observers. Integration role is generic duration/instant slice construction across many importers. Study note: typed `BeginTyped`/`ScopedTyped` allow reuse with table-specific row types while preserving the same stacking machinery.

## `sources/perfetto/src/trace_processor/importers/common/slice_tracker_unittest.cc`
Exercises translation, args attachment, nesting, parent IDs, scoped slices, zero-length cases, mismatched ends, out-of-order closure repair, callback behavior, and topmost-slice lookup. Integration role is high-value behavioral coverage for many edge cases in stack manipulation. Study note: several tests document intended semantics better than comments, especially around equal timestamps and out-of-order end events.

## `sources/perfetto/src/trace_processor/importers/common/slice_translation_table.cc`
Constructor-only translation table implementation; real behavior is inline in the header. Integration role is just the compiled symbol for the table type.

## `sources/perfetto/src/trace_processor/importers/common/slice_translation_table.h`
Defines a simple raw-name to deobfuscated-name map for slice names, backed by interned `StringId`s. `TranslateName` is identity on miss and `AddNameTranslationRule` interns both sides. Integration role is pre-insert name normalization inside `SliceTracker`. Risk/study note: translation is global within the storage, with no namespaceing per producer.

## `sources/perfetto/src/trace_processor/importers/common/slice_translation_table_unittest.cc`
Verifies default identity behavior and explicit mapping behavior for slice translation. Integration role is small regression coverage. Study note: mirrors the process-track translation tests almost exactly.

## `sources/perfetto/src/trace_processor/importers/common/stack_profile_tracker.cc`
Implements canonical interning of callsites in `StackProfileCallsiteTable`. `InternCallsite` uses a unique-row hash map keyed by the full row `(depth, parent_id, frame_id)` and inserts only on first sight. Integration role is deduplicating callsite trees across profilers and JIT/V8 importers. Risk is limited to hash-map memory growth proportional to unique callsites.

## `sources/perfetto/src/trace_processor/importers/common/stack_profile_tracker.h`
Declares the callsite interning helper and its custom row hasher. Dependencies are only storage tables and `FlatHashMap`; integration role is narrow but foundational for profile sample normalization. Study note: equality for table rows must remain stable for dedup correctness.

## `sources/perfetto/src/trace_processor/importers/common/stats_tracker.h`
Defines a context-scoped facade over `GlobalStatsTracker`. Constructor eagerly zero-emits all `kMachineAndTrace` single stats for the current context, and the rest of the API simply forwards set/increment/get operations with `machine_id` and `trace_id` filled in. Integration role is making per-trace/per-machine stats writes concise and consistent. Risk/study note: this header-only wrapper encodes an initialization side effect that callers get merely by construction.

## `sources/perfetto/src/trace_processor/importers/common/symbol_tracker.cc`
Implements deferred frame symbolization after all events are extracted. `OnEventsFullyExtracted` scans unnamed frames, trying DSO-backed symbolization first and falling back to kernel symbols; `TrySymbolizeFrame` adjusts PCs for load-bias mismatches and absolute-symbol DSOs, while `SymbolizeKernelFrame` resolves against kernel address ranges. Dependencies are `StackProfileMappingTable`, in-memory DSO/kallsyms maps, and storage string interning. Risks: symbolization quality depends entirely on prior population of `dsos_`/`kernel_symbols_`, and PC adjustment rules are subtle.

## `sources/perfetto/src/trace_processor/importers/common/symbol_tracker.h`
Declares the symbol tracker and its `Dso` struct containing load bias, symbol range map, and “absolute symbol” mode. Integration role is post-import enrichment of frame names for profiler data. Study note: symbol sources are entirely in-memory structures exposed via mutable accessors, so population is expected from other import components.

## `sources/perfetto/src/trace_processor/importers/common/synthetic_tid.h`
Defines two inline helpers for composing and recognizing synthetic TIDs by packing PID high 32 bits and TID low 32 bits into an `int64_t`. Integration role is supporting trace sources where TID alone is not globally unique. Risk: bit-packing assumes inputs fit intended widths/sign expectations; negative values or oversized IDs would be ambiguous. Study note: `IsSyntheticTid` is heuristic, not a tagged type check.

## `sources/perfetto/src/trace_processor/importers/common/system_info_tracker.cc`
Implements transient system info parsing, currently focused on Linux kernel version extraction from uname-like strings. `SetKernelVersion` only accepts `name == "Linux"`, parses major/minor from `release`, and clears state on malformed input; `SetNumCpus` is header-inline. Integration role is lightweight runtime capability/context tracking, not table persistence. Risk: version parsing ignores patch suffixes beyond major/minor and treats any parse failure as “unknown.”

## `sources/perfetto/src/trace_processor/importers/common/system_info_tracker.h`
Declares a lazily-created `Destructible` tracker stored on `TraceProcessorContext`. Important API is `GetOrCreate`, `SetKernelVersion`, `SetNumCpus`, and optional getters. Integration role is ephemeral context state available to importers needing kernel-version gating. Study note: unlike `MachineTracker`, this tracker does not write to storage directly.

## `sources/perfetto/src/trace_processor/importers/common/thread_state_tracker.cc`
Implements derivation of `thread_state` rows from sched-switch, waking, new-task, blocked-reason, and direct state-change events. Key logic: `PushSchedSwitchEvent` closes/open states for prev/next threads, `PushWakingEvent` turns blocked threads runnable or records spurious wakeups, `AddOpenState` populates running/runnable/blocked rows and links wakers when possible, and `PushBlockedReason` backfills the latest blocked row. Dependencies include `ProcessTracker`, `CpuTracker`, `StatsTracker`, and `ThreadStateTable`. Risks center on state-machine correctness under data loss, forced migration, and swapper suppression.

## `sources/perfetto/src/trace_processor/importers/common/thread_state_tracker.h`
Declares the thread-state derivation API and the `RelatedRows` cache used to find/update the last row per `utid`. Important separation: one set of methods is for inferring states from system events, another for direct thread-state event streams. Integration role is building queryable scheduling state independent of the raw source format. Study note: open states are represented with `dur = -1`, mirroring slice pending semantics.

## `sources/perfetto/src/trace_processor/importers/common/thread_state_tracker_unittest.cc`
Tests sched-switch, waking, blocked-reason, idle-thread suppression, forced migration, spurious/complex wakeup patterns, and CPU assignment in running states. Integration role is regression protection for a delicate temporal state machine. Study note: helper assertions encode key invariants, especially that only running states carry `ucpu` and blocked/runnable states do not.

## `sources/perfetto/src/trace_processor/importers/common/trace_file_tracker.cc`
Implements nested trace-file bookkeeping in `TraceFileTable` plus early metadata emission for non-container traces. `AddFileImpl` records parent-child relationships using `parsing_stack_`, `StartParsing` sets trace type, processing order, and container flag, and `DoneParsing` finalizes size and logs `trace_size_bytes` for non-container files. Dependencies include `GlobalMetadataTracker`, trace-type utilities, and storage tables. Risks: correct parentage depends on balanced `StartParsing`/`DoneParsing`, and container classification is hardcoded via `IsContainerTraceType`.

## `sources/perfetto/src/trace_processor/importers/common/trace_file_tracker.h`
Declares the file nesting tracker, including unnamed-file support and a monotonic `processing_order_`. Integration role is representing wrapper/container relationships and per-trace metadata during import. Study note: `TraceFileTable::Id` is the anchor later used by `ImportLogsTracker`.

## `sources/perfetto/src/trace_processor/importers/common/track_compressor.cc`
Implements track multiplexing to reduce track explosion by reusing per-track-set lanes. Core mechanics: `BeginInternal`/`EndInternal` manage cookie-based nest counts, `ScopedInternal` reuses tracks whose timestamp lane is free, `GetOrCreateTrackForCookie` either finds an existing cookie lane, adopts an idle one, or allocates a new lane, and `InternLegacyAsyncTrack` builds special Chrome-style async tracks with provenance args and optional process scoping/name translation. Dependencies include `TrackTracker`, `ProcessTrackTranslationTable`, track blueprints, and `ArgsTracker`. Risks: correctness depends on caller-provided cookies/timestamps and on matching legacy async semantics, especially saturating unnestable behavior.

## `sources/perfetto/src/trace_processor/importers/common/track_compressor.h`
Declares the generic track compression framework built around blueprint hashes and per-hash `TrackSet`s. Important symbols are `TrackFactory`, `NestingBehaviour`, `SliceBlueprint` wrapper that appends a `track_compressor_idx` dimension, the recommended `InternBegin/End/Scoped` APIs, and the advanced cached-factory path. Integration role is scalable track creation for async/scoped slices while preserving stable grouping via `track_group_idx_state`. Study note: the header comments are essential; this is an optimization/representation layer, not just a convenience wrapper for `TrackTracker`.
