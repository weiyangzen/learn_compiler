## `sources/perfetto/src/profiling/memory/java_hprof_producer.cc`
- Purpose: implements the Perfetto `Producer` for `android.java_hprof`, managing traced connection lifecycle, datasource setup, PID discovery, and RT-signal-triggered Java heap dumps.
- Important symbols/config: `kJavaHeapprofdSignal = __SIGRTMIN + 6`, reconnect backoff constants, `kJavaHprofDataSource`, `DoContinuousDump`, `SetupDataSource`, `StartDataSource`, `OnDisconnect`, nested `DataSource::{CollectPids,SendSignal}`.
- Dependencies/integration: uses `ProducerIPCClient`, task-runner scheduling, `JavaHprofConfig`, `/proc` helpers (`ReadStatus`, `GetUids`, `FindPidsForCmdlinePatterns`, `RemoveUnderAnonThreshold`), and `CanProfile` guardrails; integrates by registering a tracing datasource and signaling target app processes with the tracing session id in `sigqueue`.
- Risks/study notes: reconnect path explicitly destroys/reconstructs `this` in place, so lifetime assumptions matter; periodic dumps rely on weak pointers to avoid use-after-free; PID selection is partly dynamic and permission-gated, so configuration changes can silently reduce coverage.

## `sources/perfetto/src/profiling/memory/java_hprof_producer.h`
- Purpose: declares the producer-side control object for Java HPROF triggering and the per-datasource state holder.
- Important symbols/config: `State` enum (`kNotStarted`..`kConnected`), nested `DataSource`, `ConnectWithRetries`, `SetProducerEndpoint`, `DoContinuousDump`, `data_sources_`, `weak_factory_`.
- Dependencies/integration: inherits Perfetto `Producer`; depends on tracing IPC/core types, `JavaHprofConfig` generated proto, and `base::TaskRunner`.
- Risks/study notes: `DataSource` stores a mutable PID set plus copied configs, so behavior is snapshot-based per datasource instance; `weak_factory_` is deliberately last, indicating async callback invalidation is part of the class contract.

## `sources/perfetto/src/profiling/memory/log_histogram.cc`
- Purpose: provides bucket-indexing and export logic for a logarithmic histogram over `uint64_t` values.
- Important symbols/config: internal `Log2LessThan`, `LogHistogram::kMaxBucket = 0`, `GetBucket`, `GetData`.
- Dependencies/integration: only depends on STL containers; `GetData` emits `(bucket_lower_bound,count)` pairs, using `0` as a sentinel for the overflow bucket.
- Risks/study notes: bucket numbering is “largest `n` with `2^n < value`”, so exact powers of two land in the next bucket; overflow bucket encoding via `kMaxBucket == 0` is compact but ambiguous unless callers know the convention.

## `sources/perfetto/src/profiling/memory/log_histogram.h`
- Purpose: declares a fixed-size 20-bucket logarithmic histogram with append and export operations.
- Important symbols/config: `kBuckets = 20`, `values_` array, inline `Add`.
- Dependencies/integration: header-only storage and mutation except for export/bucketing code in the `.cc`; suitable for lightweight profiling stats.
- Risks/study notes: no synchronization and no reset API are provided here; bucket count is ABI/API-significant for any consumer expecting a fixed export shape.

## `sources/perfetto/src/profiling/memory/main.cc`
- Purpose: trivial binary entry point forwarding to `perfetto::profiling::HeapprofdMain`.
- Important symbols/config: `main`, `HeapprofdMain`.
- Dependencies/integration: depends entirely on `heapprofd.h`; this file only wires the executable to the profiling daemon implementation.
- Risks/study notes: no local logic; any startup behavior or argument handling lives elsewhere.

## `sources/perfetto/src/profiling/memory/malloc_interceptor_bionic_hooks.cc`
- Purpose: implements the Android/bionic malloc hook surface used by heapprofd to intercept allocations and report them through `AHeapProfile_*`.
- Important symbols/config: exported `heapprofd_*` C ABI functions, atomic `g_dispatch`, `ProfileDisabledCallback`, global `g_heap_id`, wrappers like `heapprofd_malloc`, `heapprofd_free`, `heapprofd_reallocarray`.
- Dependencies/integration: tightly coupled to bionic hook ABI (`MallocDispatch`, `android_mallopt`, `<private/bionic_malloc_dispatch.h>`), `perfetto/heap_profile.h`, and local `wrap_allocators.*`; initialization installs backing allocator pointers and starts/stops sessions.
- Risks/study notes: relaxed atomic access relies on bionic’s stronger surrounding synchronization; several legacy leak-info APIs are stubbed out; free/report ordering is intentional to avoid address reuse races.

## `sources/perfetto/src/profiling/memory/malloc_interceptor_glibc_preload.cc`
- Purpose: provides `LD_PRELOAD`-style glibc malloc overrides that report heap activity without bionic hooks.
- Important symbols/config: exported overrides for `malloc/free/calloc/realloc/...`, thread-local `inside_wrapper`, `ScopedReentrancyPreventer`, global `g_heap_id`, custom declarations for C23 `free_sized` APIs and `__libc_*` entry points.
- Dependencies/integration: uses glibc’s internal exported `__libc_*` functions plus Perfetto `wrap_allocators`; integrates by reporting through `AHeapProfile_registerHeap` and guarding recursion caused by glibc internals allocating during wrapped calls.
- Risks/study notes: correctness depends on glibc symbol/export behavior; size-aware frees intentionally ignore size/alignment hints; reentrancy guard is essential to avoid infinite recursion or allocator deadlocks.

## `sources/perfetto/src/profiling/memory/parse_smaps_unittest.cc`
- Purpose: tests `ParseSmaps` against fixture files with and without trailing newline.
- Important symbols/config: `SmapsEntry` equality helper, `ParseSmapsTest.{Smoke,SmokeNoEol}`, fixtures under `src/profiling/memory/test/data/`.
- Dependencies/integration: depends on external `perfetto/profiling/parse_smaps.h`, test utilities, and gtest/gmock matchers.
- Risks/study notes: validates only pathname/size/private_dirty/swap extraction visible in `SmapsEntry`; parser implementation is not shown here, so this file mostly documents expected output shape and EOF handling.

## `sources/perfetto/src/profiling/memory/sampler.cc`
- Purpose: defines the single global PRNG used by the sampling subsystem.
- Important symbols/config: `GetGlobalRandomEngineLocked`.
- Dependencies/integration: returns a function-local static `std::default_random_engine`; callers are expected to externally serialize access.
- Risks/study notes: deterministic seeding is controlled by callers/tests, not here; despite the name, no locking occurs in this file.

## `sources/perfetto/src/profiling/memory/sampler.h`
- Purpose: implements a Poisson-style allocation sampler that converts raw allocations into sampled attribution sizes.
- Important symbols/config: `kSamplerSeed`, `Sampler::{SetSamplingInterval,SampleSize,NextSampleInterval,NumberOfSamples}`, fields `sampling_interval_`, `sampling_rate_`, `interval_to_next_sample_`.
- Dependencies/integration: uses exponential distribution over the shared RNG; intended for heap profiling clients deciding whether to emit allocation records.
- Risks/study notes: explicitly not thread-safe; `SampleSize` returns full allocation size for allocations at least as large as the interval; comments note exponential is an approximation to geometric sampling.

## `sources/perfetto/src/profiling/memory/sampler_unittest.cc`
- Purpose: tests deterministic sampling behavior by seeding the global RNG.
- Important symbols/config: `TestLarge`, `TestSmall`, `TestSequence`.
- Dependencies/integration: exercises `Sampler` plus `GetGlobalRandomEngineLocked().seed(1)`.
- Risks/study notes: tests assume the standard library’s `default_random_engine` and exponential distribution behavior are stable enough for expected values in this environment.

## `sources/perfetto/src/profiling/memory/scoped_spinlock.cc`
- Purpose: implements slow-path acquisition and poisoning support for a tiny cross-ABI spinlock.
- Important symbols/config: retry/sleep constants, `PoisonSpinlock`, `ScopedSpinlock::LockSlow`.
- Dependencies/integration: uses `usleep` backoff and atomics; intended for shared-memory coordination where a mutex would be too heavy or ABI-sensitive.
- Risks/study notes: `Try` mode eventually gives up after roughly 1s worth of retry/sleep cycles; `blocked_us_` is approximate and based only on sleep count, not raw spin time.

## `sources/perfetto/src/profiling/memory/scoped_spinlock.h`
- Purpose: declares a 2-byte ABI-stable spinlock and RAII locker with blocking/try semantics.
- Important symbols/config: `Spinlock { locked, poisoned }`, `static_assert(sizeof(Spinlock) == 2)`, `ScopedSpinlock::Mode`, move support, `blocked_us()`.
- Dependencies/integration: uses atomics and Perfetto logging/assert macros; used in shared-memory metadata where layout stability matters.
- Risks/study notes: poisoning causes acquisition attempts to fail silently by returning an unlocked guard; move-assignment destroys and reconstructs the guard, so ownership transfer semantics are deliberate.

## `sources/perfetto/src/profiling/memory/shared_ring_buffer.cc`
- Purpose: implements the shared-memory multi-writer/single-reader packet ring buffer used between heapprofd clients and server-side unwinding/aggregation.
- Important symbols/config: memfd/tempfile creation, sealing on Android, double-mapped ring layout, `BeginWrite/EndWrite`, `BeginRead/EndRead`, corruption detection, metadata-page placement, `kGuardSize`.
- Dependencies/integration: depends on `ScopedSpinlock`, `base::ScopedFile`, `TempFile`, page-size helpers, `mmap`, and Android `memfd_create`; integrates as the core IPC data plane carrying wire-protocol records.
- Risks/study notes: buffer size must be page-aligned and power-of-two; memory ordering around header size and read/write pointers is critical; destructor contains explicit fd-close workaround for fork/closedir/free interaction, which signals known lifecycle fragility.

## `sources/perfetto/src/profiling/memory/shared_ring_buffer.h`
- Purpose: declares the ring buffer API, its metadata ABI, stats surface, and lock/error helpers.
- Important symbols/config: `Buffer`, `Stats`, `ErrorState`, `MetadataPage`, `Create/Attach`, `AcquireLock`, `InfiniteBufferForTesting`, `static_assert(sizeof(MetadataPage) == 144)`.
- Dependencies/integration: uses `PERFETTO_CROSS_ABI_ALIGNED` from `util.h`, `ScopedSpinlock`, and `base::ScopedFile`; explicitly designed for cross-ABI shared memory.
- Risks/study notes: comments emphasize that the peer may mutate shared memory without holding the lock, so every access pattern is defensive; `size_` can be lied about in tests via `InfiniteBufferForTesting`, which is useful for fuzzing edge cases.

## `sources/perfetto/src/profiling/memory/shared_ring_buffer_fuzzer.cc`
- Purpose: fuzzes reader-side robustness by synthesizing a ring buffer file from arbitrary bytes and repeatedly calling `BeginRead/EndRead`.
- Important symbols/config: `RoundToPow2`, `FuzzRingBuffer`, direct construction of `MetadataPage` from fuzzer input with cleared spinlock bits.
- Dependencies/integration: uses `SharedRingBuffer::Attach`, temp files, and page-size helpers.
- Risks/study notes: explicitly targets corrupted metadata/data interactions; the read loop touches every returned byte through a volatile pointer to force real memory access and catch invalid mappings.

## `sources/perfetto/src/profiling/memory/shared_ring_buffer_unittest.cc`
- Purpose: covers functional behavior of the ring buffer in single-threaded, attached-peer, shutdown, overflow, wraparound, misalignment, and multithreaded cases.
- Important symbols/config: helpers `ToString`, `TryWrite`, `StructuredTest`; tests `ReadShutdown`, `WriteShutdown`, `MultiThreadingTest`, `InvalidSize`, `EmptyWrite`.
- Dependencies/integration: uses `SharedRingBuffer`, `ScopedSpinlock`, threads, mutexes, and random payload generation.
- Risks/study notes: multithread test validates only eventual content accounting, not fairness; tests demonstrate write atomicity and “all-or-nothing” semantics more clearly than the implementation comments alone.

## `sources/perfetto/src/profiling/memory/shared_ring_buffer_write_fuzzer.cc`
- Purpose: fuzzes writer-side handling by preloading arbitrary metadata/payload, then attempting a `BeginWrite`/`EndWrite`.
- Important symbols/config: `FuzzingInputHeader { write_size, metadata_page }`, `FuzzRingBufferWrite`.
- Dependencies/integration: uses `SharedRingBuffer::Attach`, `AcquireLock(Mode::Try)`, temp files, and page-size helpers.
- Risks/study notes: intentionally clears spinlock state before acquisition; good target for integer-overflow, corruption, and bounds-check regressions in write-path logic.

## `sources/perfetto/src/profiling/memory/system_property.cc`
- Purpose: implements reference-counted Android system-property toggling for heapprofd startup profiling.
- Important symbols/config: RAII `SystemProperties::Handle`, `SetProperty`, `SetAll`, `UnsetProperty`, `UnsetAll`, `ResetHeapprofdProperties`, `SetAndroidProperty`.
- Dependencies/integration: uses Android `__system_property_*` APIs when available; integrates with bionic startup-profiling flags like `heapprofd.enable` and `heapprofd.enable.<process>`.
- Risks/study notes: `SetProperty` appears to check `properties_.size() == 1 || alls_ == 0` after inserting the first specific property would have been more typical than checking before `emplace`; property reset intentionally preserves `heapprofd.userdebug.mode`.

## `sources/perfetto/src/profiling/memory/system_property.h`
- Purpose: declares the property manager abstraction and its RAII handle semantics.
- Important symbols/config: nested `Handle`, `SetProperty`, `SetAll`, virtual `SetAndroidProperty`, `properties_`, `alls_`.
- Dependencies/integration: STL `map`/`string`; intended to be subclassed in tests by overriding `SetAndroidProperty`.
- Risks/study notes: lifetime of behavior is tied to handle ownership; destructor asserts internal counts are back to zero, so leaking/mis-moving handles is a correctness bug.

## `sources/perfetto/src/profiling/memory/system_property_unittest.cc`
- Purpose: verifies refcounting and cleanup behavior for global and per-process property modes, including failure cases.
- Important symbols/config: `MockSystemProperties`, ordered expectations via `InSequence`, tests for `All`, `Specific`, combined cases, and failed writes.
- Dependencies/integration: gmock override of `SetAndroidProperty`.
- Risks/study notes: tests document the intended external property write sequence precisely, which is useful because the implementation relies on implicit RAII destruction timing.

## `sources/perfetto/src/profiling/memory/unhooked_allocator.h`
- Purpose: provides a standard-conforming allocator that routes allocation through explicitly supplied unhooked `malloc/free` function pointers.
- Important symbols/config: template `UnhookedAllocator<T>`, `allocate`, `deallocate`, allocator equality operators.
- Dependencies/integration: intended for code running inside a malloc-hooked process so internal bookkeeping containers do not recurse into profiled allocators.
- Risks/study notes: OOM and size overflow call `std::terminate()` rather than propagating; allocator identity is pointer-based, which matches its intended low-level use.

## `sources/perfetto/src/profiling/memory/unwinding.cc`
- Purpose: implements stack unwinding of heap allocation records plus the async worker that drains client sockets/shared memory and hands records back to the main producer thread.
- Important symbols/config: `CreateRegsFromRawData`, `DoUnwind`, `UnwindingWorker`, `AllocRecordArena`, batching constants (`kUnwindBatchSize`, `kRecordBatchSize`), `kSkipMaps`.
- Dependencies/integration: heavy dependency on `unwindstack`, `/proc` maps/mem access, `SharedRingBuffer`, `WireMessage`, `base::UnixSocket`, task runners, and `UnwindingMetadata`; this is the central translation point from raw client wire records to `AllocRecord`/`FreeRecord`/`HeapNameRecord`.
- Risks/study notes: reparsing maps is rate-limited and may be retried once on invalid-map/dex-map warnings; destructor synchronizes via posted task and condition variable; disconnect handling is subtle because it can drain residual shared-memory bytes after socket closure.

## `sources/perfetto/src/profiling/memory/unwinding.h`
- Purpose: declares raw-register conversion, unwinding entry points, the alloc-record reuse arena, and the threaded worker/delegate interface.
- Important symbols/config: `CreateRegsFromRawData`, `DoUnwind`, `AllocRecordArena`, `UnwindingWorker::Delegate`, `HandoffData`, `ClientData`, `ReadAndUnwindBatchResult`.
- Dependencies/integration: depends on `unwindstack`, `ThreadTaskRunner`, Unix sockets, unwound message types, and wire protocol structures.
- Risks/study notes: public exposure of `ClientData` and `HandleBuffer` is specifically for tests/fuzzers; `thread_task_runner_` is documented as “keep last” because destruction order is part of thread-safety.

## `sources/perfetto/src/profiling/memory/unwinding_fuzzer.cc`
- Purpose: fuzzes wire-message parsing and unwind handling by feeding arbitrary bytes into `UnwindingWorker::HandleBuffer`.
- Important symbols/config: `NopDelegate`, `FuzzUnwinding`, `UnwindingMetadata` opened on `/proc/self/maps` and `/proc/self/mem`.
- Dependencies/integration: uses real process memory/maps with dummy delegate and empty socket/shmem state.
- Risks/study notes: because arbitrary input is treated as a wire buffer, this is mainly a parser/unwinder hardening harness rather than a realistic protocol-flow test.

## `sources/perfetto/src/profiling/memory/unwinding_unittest.cc`
- Purpose: tests stack overlay memory, `/proc/self/maps` parsing, register capture offsets, real self-unwinding, forced reparse behavior, and alloc-record arena smoke behavior.
- Important symbols/config: `AssertFunctionOffset`, `UnsafeMemcpy`, `GetRecord`, tests `DoUnwind` and `DoUnwindReparse`.
- Dependencies/integration: uses live `/proc/self/{maps,mem}`, `unwindstack::AsmGetRegs`, `FDMaps`, `StackOverlayMemory`, and C++ demangling to validate first-frame function names.
- Risks/study notes: some tests are skipped under ASAN because `/proc/self/maps` semantics change; these are close to integration tests and rely on current toolchain/unwinder behavior.

## `sources/perfetto/src/profiling/memory/unwound_messages.h`
- Purpose: defines the post-unwind record types passed around inside heapprofd.
- Important symbols/config: `AllocRecord`, `FreeRecord`, `HeapNameRecord`.
- Dependencies/integration: combines `wire_protocol` payload structs with `unwindstack::FrameData` and build IDs; used between unwinding workers and trace-writing logic.
- Risks/study notes: structures are not marked ABI-stable here and are internal C++ transport objects, unlike the wire protocol structs.

## `sources/perfetto/src/profiling/memory/util.h`
- Purpose: defines `PERFETTO_CROSS_ABI_ALIGNED`, a macro for making struct layout consistent between 32-bit and 64-bit builds.
- Important symbols/config: `#define PERFETTO_CROSS_ABI_ALIGNED(type) alignas(sizeof(type)) type`.
- Dependencies/integration: used by shared-memory metadata and wire-protocol structs where exact field alignment/size matters across ABIs.
- Risks/study notes: this is a low-level ABI helper; downstream static asserts are the real enforcement points.

## `sources/perfetto/src/profiling/memory/wire_protocol.cc`
- Purpose: serializes/deserializes heap profiling records into the shared ring buffer and resolves per-heap sampling intervals from client config.
- Important symbols/config: `SendWireMessage`, `ReceiveWireMessage`, `GetHeapSamplingInterval`, helper `WithBuffer`, `UnsafeMemcpy`, `ViewAndAdvance`.
- Dependencies/integration: depends on `SharedRingBuffer`, `ScopedSpinlock`, and wire-protocol structs; `SendWireMessage` is the client-side producer path and `ReceiveWireMessage` is the server-side consumer path.
- Risks/study notes: write failures normalize to `errno = EAGAIN`/`EMSGSIZE`; `UnsafeMemcpy` exists specifically to bypass sanitizer/MTE/FORTIFY issues on copied stack payloads; deserialization returns borrowed pointers into the caller-owned buffer.

## `sources/perfetto/src/profiling/memory/wire_protocol.h`
- Purpose: declares the cross-process wire format used between heapprofd client libraries and the daemon.
- Important symbols/config: `ClientConfiguration{Heap}`, `RecordType`, `AllocMetadata`, `FreeEntry`, `HeapName`, `WireMessage`, `HandshakeFDs`, static ABI size asserts, socket constants.
- Dependencies/integration: depends on `unwindstack` arch enums/constants, `SharedRingBuffer`, `perfetto/heap_profile.h`, and `util.h`; these structs are the on-wire and shared-memory contract.
- Risks/study notes: ABI is tightly pinned with size asserts (`AllocMetadata == 328`, `ClientConfiguration == 4656`, etc.); comments still mention a “record size” prefix, but actual send/receive code here uses ring-buffer packetization rather than an explicit size field in the wire payload.

## `sources/perfetto/src/profiling/memory/wire_protocol_unittest.cc`
- Purpose: tests round-trip alloc/free message transport over shared ring buffer and heap sampling interval resolution.
- Important symbols/config: equality helpers for `AllocMetadata`/`FreeEntry`, `CopyFD`, tests `AllocMessage`, `FreeMessage`, and `GetHeapSamplingInterval` variants.
- Dependencies/integration: uses `SharedRingBuffer::Create/Attach`, Unix socket fd passing, and the wire protocol APIs.
- Risks/study notes: test coverage is focused on message shape and heap-interval lookup; `HeapName` message path is not covered here.

## `sources/perfetto/src/profiling/memory/wrap_allocators.cc`
- Purpose: provides reusable wrappers that call the real allocator function and report alloc/free activity to the Perfetto heap profiling API.
- Important symbols/config: `wrap_malloc`, `wrap_calloc`, `wrap_memalign`, `wrap_posix_memalign`, `wrap_free*`, `wrap_realloc`, `wrap_reallocarray`, `wrap_pvalloc`, helper `RoundUpToSysPageSize`.
- Dependencies/integration: depends on `AHeapProfile_reportAllocation` / `AHeapProfile_reportFree`; used by both bionic-hook and glibc-preload interceptors.
- Risks/study notes: free is reported before deallocation to avoid address-reuse races; `reallocarray` explicitly skips reporting on multiplication overflow and just delegates; `calloc` reports `nmemb * size` without explicit overflow handling.

## `sources/perfetto/src/profiling/memory/wrap_allocators.h`
- Purpose: declares the allocator wrapper entry points shared by interceptor implementations.
- Important symbols/config: prototypes for wrapped alloc/free/realloc variants including size-aware free and `reallocarray`.
- Dependencies/integration: C-style function-pointer interface makes this easy to bind to platform allocator ABIs.
- Risks/study notes: header carries the abstraction boundary; policy details like report ordering live in the `.cc`.

## `sources/perfetto/src/profiling/perf/BUILD.gn`
- Purpose: build graph for the perf sampling producer (`traced_perf`), its main library pieces, tests, and dependencies.
- Important symbols/config: targets `traced_perf`, `traced_perf_main`, `producer`, `common_types`, `unwinding`, `regs_parsing`, `proc_descriptors`, `producer_unittests`; guarded by `assert(enable_perfetto_traced_perf)`.
- Dependencies/integration: wires perf profiling against tracing service IPC, unwindstack, proto targets, tracefs, and tests/fuzzer GN templates.
- Risks/study notes: `assert_no_deps` gate forbids accidental Abseil linkage in some standalone/generator builds; dependency structure shows `producer` as the main integration node.

## `sources/perfetto/src/profiling/perf/common_types.h`
- Purpose: defines the internal data model for raw perf samples, queued unwind work, and completed unwound samples.
- Important symbols/config: `CommonSampleData`, `ParsedSample`, `UnwindEntry`, `CompletedSample`.
- Dependencies/integration: depends on Linux perf constants and `unwindstack` regs/frame/error types; these types bridge event reading, unwinding, and trace output.
- Risks/study notes: move-only semantics on `ParsedSample` and `CompletedSample` avoid expensive accidental copies; `follower_counts` models grouped perf counters alongside the timebase count.

## `sources/perfetto/src/profiling/perf/event_config.cc`
- Purpose: parses `PerfEventConfig` protobufs into validated `perf_event_attr` setups plus higher-level metadata describing how sampling/polling should run.
- Important symbols/config: defaults for frequency/ring-buffer pages/read tick/descriptor timeout/unwind-state clearing, helpers `ParseTracepointAndResolveId`, `ReadPmuTypeFromSysfs`, `ParseTargetFilter`, `ChooseActualRingBufferPages`, `ToPerfCounter`, `ToClockId`, `WithEventModifiers`, `MakePerfCounter`, and `EventConfig::{Create,CreatePolling,CreateSampling}`.
- Dependencies/integration: depends on generated perf protos, `perf_event.h`, tracepoint-id lookup callback, page-size helpers, and `regs_parsing`; this is the normalization boundary from trace config to kernel syscall parameters.
- Risks/study notes: supports both legacy and newer config shapes; rejects invalid raw-event specifications and unsupported unwind modes; sample-type construction carefully distinguishes normal user unwinding from `UNWIND_KERNEL_FRAME_POINTER`, where the kernel walks userspace frame pointers and userspace stack/regs capture is disabled.

## `sources/perfetto/src/profiling/perf/event_config.h`
- Purpose: declares `EventConfig`, `PerfCounter`, `TargetFilter`, and `ProcessSharding` as the canonical parsed representation of perf profiling configuration.
- Important symbols/config: `RecordingMode`, `PerfCounter::{BuiltinCounter,Tracepoint,RawEvent}`, accessor surface for perf attrs, follower events, filter, unwind mode, and guardrail values.
- Dependencies/integration: uses generated config protos and `perf_event_attr`; designed to be consumed by event reader/producer setup code.
- Risks/study notes: stores a full copy of raw `DataSourceConfig`; accessor `perf_attr()` returns a non-const pointer via `const_cast`, so callers can mutate the underlying syscall struct even on a const `EventConfig`.

## `sources/perfetto/src/profiling/perf/event_config_unittest.cc`
- Purpose: validates config parsing, defaults, legacy compatibility, timebase/follower selection, counter polling, unwind-mode handling, target filtering, tracepoint resolution, and event modifiers.
- Important symbols/config: helper `CreateEventConfig`, tests spanning ring-buffer validation, frequency/period selection, polling mode, callstack modes, clock ids, grouped mixed-type followers, raw-event rejection, and modifiers.
- Dependencies/integration: uses generated config protos and gtest.
- Risks/study notes: these tests are the clearest spec for compatibility behavior, especially around legacy `all_cpus`, default user-frame unwinding, and `UNWIND_KERNEL_FRAME_POINTER`.

## `sources/perfetto/src/profiling/perf/event_reader.cc`
- Purpose: opens perf events, mmaps/reads kernel perf buffers, parses sample records, and exposes either polled counter snapshots or sampled `ParsedSample` objects.
- Important symbols/config: local `perf_event_open`, `PerfEventOpen`, `MaybeApplyTracepointFilter`, `PerfRingBuffer::{Allocate,ReadRecordNonconsuming,Consume}`, `EventReader::{ConfigureEvents,ReadCounters,ReadUntilSample,ParseSampleRecord,EnableEvents,DisableEvents}`.
- Dependencies/integration: depends on `perf_event_open`, `mmap`, `ioctl`, `event_config`, `regs_parsing`, and `CommonSampleData`; this is the kernel-facing ingestion layer for perf profiling.
- Risks/study notes: ring-buffer synchronization uses acquire/release semantics against kernel-owned `data_head/data_tail`; sample parsing supports only a specific subset of `sample_type` flags; comments note newer kernels may pad sample records, so parsing now allows trailing zero padding.

## `sources/perfetto/src/profiling/perf/event_reader.h`
- Purpose: declares the perf ring-buffer wrapper and per-CPU event reader abstraction.
- Important symbols/config: `PerfRingBuffer`, `EventReader`, `ConfigureEvents`, `ReadCounters`, `ReadUntilSample`, `EnableEvents`, `DisableEvents`, fixed `kMaxPerfRecordSize = 64k`.
- Dependencies/integration: uses `perf_event_mmap_page`, `base::ScopedFile`, `EventConfig`, and common perf sample types.
- Risks/study notes: `EventReader` is move-only and CPU-bound; ring buffer presence is the switch between sampling and polling modes.

## `sources/perfetto/src/profiling/perf/frame_pointer_unwinder.cc`
- Purpose: implements a lightweight frame-pointer-based unwinder for selected architectures as an alternative to DWARF unwinding.
- Important symbols/config: `FramePointerUnwinder::{Unwind,TryUnwind,DecodeFrame,IsFrameValid}`, arch-specific FP register selection for ARM64/X86_64/RISCV64.
- Dependencies/integration: depends on map lookup, process memory reads, `unwindstack::Elf` symbolization, and architecture enums/register layouts; integrates as a perf unwinding strategy for sampled userspace stacks.
- Risks/study notes: only supports a subset of architectures; correctness depends on valid frame-pointer chains and aligned stacks; on failure it records `ERROR_UNSUPPORTED` or `ERROR_INVALID_MAP` rather than attempting fallback inside this file.
