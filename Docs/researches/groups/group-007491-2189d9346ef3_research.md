## `sources/perfetto/src/profiling/perf/frame_pointer_unwinder.h`
Declares a lightweight userspace frame-pointer unwinder around `libunwindstack` inputs: `Maps`, mutable `Regs`, and process `Memory`. Key API is `Unwind()`, with error/warning reporting via `LastErrorCode()` and `warnings()`, plus `ConsumeFrames()` to transfer accumulated `FrameData`. It only advertises support for `ARCH_ARM64` and `ARCH_X86_64` despite including RISCV64 register enums, so RISCV-related includes likely support register access elsewhere or planned expansion. Integration-wise this is the alternative unwinding backend selected by the perf unwinder thread; risks are architecture gaps, mutation of `regs_`, and hidden correctness constraints in private helpers (`DecodeFrame`, `IsFrameValid`) whose implementation is not shown here.

## `sources/perfetto/src/profiling/perf/frame_pointer_unwinder_unittest.cc`
Unit tests build fake `unwindstack::Regs` and `Memory` implementations to exercise `FramePointerUnwinder` without live `/proc` state. `RegsFake::set_fp` models ABI-specific FP registers for ARM64, x86_64, and RISCV64; `MemoryFake` is byte-addressable and partial-read aware, matching unwinder expectations. Coverage checks unsupported-arch rejection, invalid-map failure when `Maps` is empty, and a minimal valid x86_64 frame chain with a mapped return PC. Study note: tests confirm externally visible behavior and supported-arch policy, but do not expose stack validation or symbol-resolution semantics because the `.cc` implementation is absent.

## `sources/perfetto/src/profiling/perf/main.cc`
Minimal process entrypoint that forwards `argc/argv` to `perfetto::TracedPerfMain`. Purpose is separation of binary main from implementation logic in `traced_perf.cc`. Integration role is purely executable wiring; no configuration or error handling lives here.

## `sources/perfetto/src/profiling/perf/perf_producer.cc`
Core producer implementation for the `linux.perf` data source and metatrace source. It translates `PerfEventConfig` into per-CPU `EventReader`s, emits trace defaults packets, schedules periodic reads, filters sampled processes, coordinates async `/proc/<pid>/{maps,mem}` acquisition, and hands stack samples to a dedicated `Unwinder`. Important local helpers include CPU mask construction from sysfs, clock-id translation, process-shard selection, skip/error enum mapping, and callchain heuristics like `LooksLikeKernelThread()`. Main risks are lifecycle complexity across reader/unwinder/service threads, PID reuse, delayed proc-fd races on Android, queue backpressure causing sample loss, and premature data-source purge on memory guardrails; tests in this subset only directly validate filter logic, not the full state machine.

## `sources/perfetto/src/profiling/perf/perf_producer.h`
Defines the producer’s public and internal state model. `PerfProducer` implements `Producer`, `ProcDescriptorDelegate`, and `Unwinder::Delegate`, reflecting its position between tracing service IPC, proc-fd acquisition, kernel event reading, unwinding, and serialization. Important nested types are `ProcessTrackingStatus`, `DataSourceState`, and `SampleSkipReason`; together they model per-data-source process scoping and shutdown semantics. Study note: comments here are valuable for threading and pipeline architecture, especially the three-stage design and the distinction between producer-thread process state and unwinder-thread state.

## `sources/perfetto/src/profiling/perf/perf_producer_unittest.cc`
Focused tests for `PerfProducer::ShouldRejectDueToFilter`, covering PID allow/deny lists, cmdline glob filters, explicit exclusion precedence, process sharding, and `additional_cmdline_count` memoization. The helper injects synthetic cmdlines through the callback parameter, so tests are deterministic and isolated from `/proc`. This file is the strongest specification of target-filter semantics visible in the prompt. Risk gap: it does not cover producer behavior when cmdline reads fail, async proc-fd timeouts, or interactions between filter decisions and unwinder queueing.

## `sources/perfetto/src/profiling/perf/proc_descriptors.cc`
Implements proc descriptor acquisition backends. `DirectDescriptorGetter` opens `/proc/<pid>`, validates ownership via `fstat`, then opens `maps` and `mem` with `O_CLOEXEC`; `AndroidRemoteDescriptorGetter` instead signals the target process and receives file descriptors over an inherited Unix socket. Integration role is to hide platform privilege differences from `PerfProducer`. Risks are process-exit races, reliance on Android-side signal/socket setup, and the fact that `OnDataAvailable` assumes two fds arrive in-order with minimal framing.

## `sources/perfetto/src/profiling/perf/proc_descriptors.h`
Declares the proc-fd abstraction boundary. `ProcDescriptorDelegate` receives `pid`, `uid`, `maps_fd`, and `mem_fd`; `ProcDescriptorGetter` supports synchronous or delayed lookup via `RequiresDelayedRequest()`. Two implementations are exposed: direct `/proc` opening and Android remote retrieval backed by `base::UnixSocket::EventListener`. Study note: this interface is central to keeping unwinding platform-specific privilege handling out of `PerfProducer`.

## `sources/perfetto/src/profiling/perf/regs_parsing.cc`
Converts perf-sampled register payloads into the correct `unwindstack::Regs` subclass. Key pieces are `PerfUserRegsMask()` for configuring perf sampling masks, `ArchForAbi()` for downshifting 64-bit daemon arch to 32-bit sampled ABI where supported, `RawRegisterData` as an intermediate dense array, and `ToLibUnwindstackRegs()` for per-arch conversion. It explicitly handles ARM/ARM64, x86/x86_64, and RISCV64, including the ARM64-to-ARM32 PC fixup when sampling 32-bit userspace from a 64-bit kernel. Main risks are ABI/header coupling to kernel UAPI register numbering and unsupported scenarios like 64-bit samples on 32-bit daemons.

## `sources/perfetto/src/profiling/perf/regs_parsing.h`
Public API for perf register handling. `PerfUserRegsMaskForArch()` returns the bitmask that event setup must request from perf, and `ReadPerfUserRegsData()` parses the variable-length raw sample buffer, advancing the caller’s pointer. Integration role is between perf record parsing and stack unwinding setup. Study note: correctness depends on the caller using the matching register mask described in the header comment.

## `sources/perfetto/src/profiling/perf/traced_perf.cc`
Implements the standalone `traced_perf` daemon main loop. It parses `--background` and `--version`, optionally daemonizes, chooses `DirectDescriptorGetter` or `AndroidRemoteDescriptorGetter` based on build flag, creates `PerfProducer`, optionally notifies a file descriptor once all data sources are registered, then connects to the tracing service and runs the task runner. Important configuration is environment-driven on Android (`ANDROID_SOCKET_traced_perf`) and for startup sync (`TRACED_PERF_NOTIFY_FD`). Risks are mostly operational: inherited socket/env correctness, backgrounding behavior, and dependence on platform task-runner/socket integration.

## `sources/perfetto/src/profiling/perf/traced_perf.h`
Tiny declaration header exposing `int TracedPerfMain(int argc, char** argv);`. Integration role is simply to separate implementation from `main.cc`. No substantive logic or configuration lives here.

## `sources/perfetto/src/profiling/perf/unwind_queue.h`
Defines a fixed-size, power-of-two, single-producer/single-consumer ring buffer template used between the producer thread and unwinder thread. `BeginWrite`/`CommitWrite` and `BeginRead`/`CommitNewReadPosition` provide minimal lock-free coordination with acquire/release ordering; `WriteView` explicitly reports full-buffer failure. Integration role is backpressure-sensitive transport for `UnwindEntry`. Risks are intentional constraints: only one writer and one reader are safe, entries are default-constructed in-place, and consumers can leave holes by marking entries invalid before advancing the read pointer.

## `sources/perfetto/src/profiling/perf/unwind_queue_unittest.cc`
Validates queue semantics in straight-line and wraparound cases. The tests show expected behavior for full-buffer detection, partial reads, modulo indexing, and reader catch-up. This is useful as executable documentation for the SPSC contract. It does not exercise concurrency or memory-order races, so confidence is limited to logical indexing behavior.

## `sources/perfetto/src/profiling/perf/unwinding.cc`
Implements the dedicated unwinder thread and its state machine. It consumes `UnwindEntry`s, waits for per-process proc-fd readiness, unwinds via either `FramePointerUnwinder`, `unwindstack::Unwinder`, or kernel-supplied frame-pointer callchains, retries on stale maps, symbolizes kernel addresses, and posts completed or skipped samples back to `PerfProducer`. Important details include deferred shutdown handling, sampled-stack overlaying onto `/proc/<pid>/mem`, queue-footprint accounting, periodic cache clearing, and synchronization around global `unwindstack::Elf` cache toggling. Risks are concentrated in concurrency, PID reuse, dependence on mutable libunwindstack global cache state, and long-tail unwind latency affecting queue drain fairness.

## `sources/perfetto/src/profiling/perf/unwinding.h`
Declares the unwinder subsystem and its ownership wrapper. `Unwinder` encapsulates per-data-source/per-process unwinding state, shared queue access, and callbacks to the producer; `UnwinderHandle` guarantees construction/destruction on the dedicated task thread and exposes `operator->()` for posting work. Important configuration includes `kUnwindQueueCapacity = 1024` and the `UnwindMode` enum distinguishing unwindstack, userspace FP, and kernel FP modes. Study note: comments here explain why out-of-order sample processing is allowed and why unwinding is isolated from the main producer thread.

## `sources/perfetto/src/profiling/smaps/BUILD.gn`
Builds the `smaps` profiling parser as a `source_set` and its unit tests. Runtime deps show the feature serializes into trace protos and depends on base utilities plus protozero; tests additionally pull generated config/trace C++ protos and gtest/gmock. Integration role is library packaging only. Notable detail: copyright year is `2026`, matching the new smaps feature timeline.

## `sources/perfetto/src/profiling/smaps/smaps.cc`
Implements parsing and compact serialization of `/proc/<pid>/smaps`. `StringInterner` stabilizes mapping names, `Vma` stores selected per-region counters, `kSmapsFieldDefs` ties config enums to struct fields and output proto field ids, and `ParseAndSerializeSmaps()` optionally aggregates by mapping name before emitting packed repeated fields. The parser distinguishes VMA header lines from metric lines by colon/space position and only parses requested fields, defaulting to `Size`, `Rss`, `Anonymous`, and `Swap`. Risks are text-format sensitivity to kernel smaps formatting, lossy aggregation by name, and reliance on `strtoull` permissiveness for `kB` suffices.

## `sources/perfetto/src/profiling/smaps/smaps_unittest.cc`
End-to-end tests feed synthetic smaps text through `ParseAndSerializeSmaps()` using a pipe-backed `FILE*`, then decode the resulting trace proto. Coverage verifies default aggregated mode, selective field capture from config, and unaggregated mode with repeated mapping names. The large fixture demonstrates how unnamed mappings intern as empty string id `0` and how aggregation order follows `string_table` order. Risk gap: tests do not probe malformed input, unexpected kernel fields, or extremely large string tables.

## `sources/perfetto/src/proto_utils/BUILD.gn`
Defines the proto conversion utilities: `txt_to_pb`, `pb_to_txt`, CLI `main`, optional WASM target, generated descriptor blobs, and unit tests. Dependencies reveal the implementation is descriptor-driven and shared across native CLI and UI/WASM use. `enable_perfetto_ui` gates the web build. Integration-wise this is tooling rather than trace collection runtime.

## `sources/perfetto/src/proto_utils/main.cc`
CLI wrapper for converting TraceConfig pbtxt to binary proto and back. It reads stdin or a file, dispatches on `txt_to_pb`/`pb_to_txt`, and prints usage/errors to stdout/stderr in a simple Unix-filter style. Only TraceConfig is wired in this binary despite the library supporting TraceSummarySpec too. Risk: binary output is written with `fwrite` to stdout, so misuse in terminals/pipelines can be awkward but intentional.

## `sources/perfetto/src/proto_utils/pb_to_txt.cc`
Descriptor-driven binary-proto to textproto conversion. `PbToTxt()` constructs a `trace_processor::DescriptorPool`, loads a serialized `FileDescriptorSet`, then uses `protozero_to_text::ProtozeroToText` with newline formatting. Exposed entrypoints are `TraceConfigPbToTxt` and `TraceSummarySpecPbToTxt`, each bound to a specific embedded descriptor blob and fully-qualified message name. Integration role is shared utility logic for CLI, tests, and WASM.

## `sources/perfetto/src/proto_utils/pb_to_txt.h`
Declares the two native conversion entrypoints from binary proto bytes to textproto strings. It is intentionally narrow and message-specific. Study note: there is no generic API exposed here; descriptor/message selection is fixed by the implementation.

## `sources/perfetto/src/proto_utils/pb_to_txt_unittest.cc`
Round-trip-oriented tests for binary-to-text conversion. They validate empty and populated `TraceConfig`, plus `TraceSummarySpec` including nested SQL messages built via pbzero. The expected text output is exact, so these tests also lock down formatting conventions of `ProtozeroToText`. Risk: formatting changes upstream could break tests even if semantic conversion stays correct.

## `sources/perfetto/src/proto_utils/txt_to_pb.cc`
Descriptor-driven textproto parsing for `TraceConfig` and `TraceSummarySpec`. It delegates to `protozero::TextToProto` with embedded descriptor blobs and fixed root message names, returning `StatusOr<std::vector<uint8_t>>`. Purpose is the inverse of `pb_to_txt.cc`. Integration role is shared by CLI, tests, and WASM bindings.

## `sources/perfetto/src/proto_utils/txt_to_pb.h`
Public declarations for `TraceConfigTxtToPb` and `TraceSummarySpecTxtToPb`, both defaulting the virtual file name to `"-"` for diagnostics. The API surface is small and error-aware via `StatusOr`. Study note: callers that care about parse diagnostics can pass a real filename.

## `sources/perfetto/src/proto_utils/txt_to_pb_unittest.cc`
Large conformance suite for the textproto parser. It exercises scalars, enums, nesting, cross-file embedded configs, comments, escapes, negative numbers, EOF handling, exact error strings, and TraceSummarySpec support. This file is effectively the behavioral spec for accepted pbtxt syntax and diagnostic quality. Important risk signal: TODOs note uncovered cases like integer overflow, unsigned negatives, unterminated strings, and `oneof` handling.

## `sources/perfetto/src/proto_utils/wasm.cc`
WASM bridge exposing the proto conversion utilities to JavaScript via Emscripten. It uses a single static 16 MiB exchange buffer `wasm_buf`; pb-to-text writes plain text back into the buffer, while text-to-pb prefixes success/failure status in byte `0` and stores either proto bytes or an error string after it. Exported C symbols cover buffer access plus TraceConfig and TraceSummarySpec conversions. Risks are fixed buffer size, shared global mutable buffer, and ad hoc ABI encoding that callers must honor exactly.

## `sources/perfetto/src/protovm/BUILD.gn`
Build file for the `protovm` component, its generated test proto library, and unit tests. The main component groups allocator, parser/executor, cursor, VM, and proto mutation support against `protos/perfetto/protovm` and protozero. Integration role is packaging a self-contained VM subsystem; this subset only shows allocator and compiler-related pieces. Test deps indicate substantial internal coverage beyond what is visible here.

## `sources/perfetto/src/protovm/allocator.cc`
Implements memory-accounted allocation for mutable proto VM nodes. `Allocator` enforces a hard byte budget across slab-allocated `Node`/`MapNode` objects and heap-copied byte blobs, with recursive deletion routines that walk `Node::Message`, repeated-field map structures, and `Node::Bytes`. Error handling uses `PROTOVM_ABORT`/`PROTOVM_RETURN`, so allocation failure is reported as `StatusOr` rather than silent nulls. Main risks are manual recursive ownership logic, dependence on `Node` variant layout, and the need to keep `used_memory_bytes_` perfectly balanced across all paths.

## `sources/perfetto/src/protovm/allocator.h`
Declares the allocator API and documents its role as centralized memory governor for `RwProto`. The templated `CreateNode<T>` constructs variant payloads in slab memory; `CreateMapNode` handles keyed ownership pairs; deletion APIs explicitly distinguish deleting a node from deleting only referenced payloads. Important constants are `kNodeSize` and `kNodeAlign`, derived from the larger/aligned of `Node` and `MapNode`. Study note: ownership is expressed through `OwnedPtr`, so correct use depends on the custom pointer semantics from unseen files.

## `sources/perfetto/src/protovm/compiler/BUILD.gn`
Builds the ProtoVM compiler library, host executable, embedded descriptors, and compiler unit tests. Dependencies show the compiler consumes compile-config protos, emits VM program protos, parses textproto, and uses trace-processor descriptor utilities. Multiple embedded descriptors are generated for trace, winscope, compile config, and VM program schemas. Integration role is host-side compilation tooling rather than runtime VM execution.

## `sources/perfetto/src/protovm/compiler/compiler.cc`
Implements the compiler front-end from `CompileConfig` textproto plus descriptor set to binary `VmProgram`. Flow is: load external descriptors into `DescriptorPool`, parse compile config via embedded descriptor, resolve `root_message`, then translate each `CompileCommand` into lower-level instruction emission through `InstructionEmitter`. Important command handlers are `ParseSet`, `ParseDel`, `ParseMerge`, and `ParseEnterScope`; `del` enforces exactly one of `if_src_present` or `dst_key_field`, while abort-level defaults translate to VM instruction behavior. Risks are descriptor resolution errors, path-name dependence on loaded schema, and reliance on unseen `InstructionEmitter` semantics for correctness of generated bytecode.

## `sources/perfetto/src/protovm/compiler/compiler.h`
Declares `Compiler` as a thin orchestration layer around `DescriptorPool` and `InstructionEmitter`. `Compile()` takes raw config textproto and descriptor bytes; helper methods parse command variants and convert repeated string fields into path vectors via `ParsePath`. Important aliases tie compile-time abort levels and cursor enums directly to pbzero-generated VM proto enums. Study note: this header makes clear the compiler is schema-driven and does not hardcode field ids itself.

## `sources/perfetto/src/protovm/compiler/compiler_unittest.cc`
Golden-style tests validate that high-level compile configs produce expected `VmProgram` textproto. The fixture loads the VM program descriptor to normalize emitted binary back to canonical text, then compiles against combined trace and winscope descriptors. Coverage includes `set`, `del` variants, merge/recursive merge, keyed merge, `enter_scope`, abort-level translation, empty paths, extension-field resolution, and invalid field-name errors. This is the best visible spec for compiler lowering behavior and demonstrates that descriptor-based name resolution extends across multiple descriptor sets.
