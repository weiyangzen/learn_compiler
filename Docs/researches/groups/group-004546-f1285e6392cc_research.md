## `sources/bpf-next/tools/perf/util/arm-spe.c`
- Purpose: implements Arm SPE decoding inside perf’s AUX trace framework, converting raw SPE packets into synthesized perf samples for cache/TLB/memory/branch/instruction views.
- Important symbols: `struct arm_spe` owns session state, metadata, synthesized event IDs, and time conversion; `struct arm_spe_queue` owns per-queue decoder/buffer/thread state; `arm_spe_process_auxtrace_info()` wires the decoder into `session->auxtrace`; `arm_spe_sample()` decides which synthesized events to emit from one decoded `arm_spe_record`.
- Configuration/dependencies: depends heavily on `auxtrace.[ch]`, `perf_session`, `machine`, `thread`, `perf_tsc_conversion`, and the external Arm decoder APIs (`arm-spe-decoder/*`). Metadata layout comes from `arm-spe.h`; CPU MIDR matching uses arm64 cputype helpers.
- Integration role: participates in ordered-event replay. AUXTRACE records are queued, decoded in timestamp order via `auxtrace_heap`, and emitted as synthetic samples with perf sample fields populated (`ip`, `addr`, `phys_addr`, `data_src`, branch stack, SIMD flags, etc.).
- Risks: correctness depends on ordered events and usable timestamps unless “timeless” mode is active; old metadata version 1 forces less accurate data-source decoding; per-thread mode on heterogeneous systems can lose CPU-specific metadata lookup; decode errors are skipped and processing continues; branch stack support is intentionally capped to two entries (`PBT + TGT`), even if larger sizes are requested.
- Study notes: the most important paths are `arm_spe_process_event()` -> queue update/process -> `arm_spe_run_decoder()` -> `arm_spe_sample()`, plus the data-source synthesis path `arm_spe__synth_data_source()` / `arm_spe__synth_ds()` for vendor-specific memory attribution.

## `sources/bpf-next/tools/perf/util/arm-spe.h`
- Purpose: declares the public perf-side Arm SPE interface and defines the AUXTRACE metadata layout constants consumed by recording and decoding.
- Important symbols: metadata enums for v1/v2 headers (`ARM_SPE_PMU_TYPE`, `ARM_SPE_HEADER_VERSION`, `ARM_SPE_CPU_MIDR`, `ARM_SPE_CAP_EVENT_FILTER`, etc.), `ARM_SPE_HEADER_CURRENT_VERSION`, and APIs `arm_spe_recording_init()`, `arm_spe_process_auxtrace_info()`, `arm_spe_pmu_default_config()`.
- Dependencies: depends on perf core types (`perf_session`, `perf_pmu`, `perf_event_attr`) and must stay ABI-compatible with the `perf_record_auxtrace_info.priv[]` layout used by producers/consumers.
- Integration role: this header is the contract between SPE recording setup and SPE decoding.
- Risks/study notes: the enum ordering is part of an implicit binary metadata schema; changes here must match both recording-side writers and decoding-side readers.

## `sources/bpf-next/tools/perf/util/arm64-frame-pointer-unwind-support.c`
- Purpose: provides an AArch64-specific helper to recover the caller of the leaf frame when frame-pointer unwinding is enabled.
- Important symbols: `get_leaf_frame_caller_enabled()` gates the feature on `CALLCHAIN_FP` and LR availability; `get_leaf_frame_caller_aarch64()` temporarily patches missing `PC`/`SP` into `regs_dump`, runs `unwind__get_entries()`, then returns either caller/callee depending on `callchain_param.order`.
- Dependencies: uses perf callchain/unwind infrastructure, `perf_sample__user_regs()`, and arm64 perf register numbering from `arch/arm64/.../perf_regs.h`.
- Integration role: fills a gap in unwinding when the leaf frame’s caller is not directly available from recorded registers.
- Risks/study notes: it mutates `sample` register state in place and restores it after unwind, so callers depend on that restoration path; the function returns `ret` on error even though the type is `u64`, so negative unwind errors become unsigned values unless the caller treats `0`/non-zero carefully.

## `sources/bpf-next/tools/perf/util/arm64-frame-pointer-unwind-support.h`
- Purpose: declares the AArch64 leaf-frame caller helper.
- Important symbols: `get_leaf_frame_caller_aarch64(struct perf_sample *, struct thread *, int user_idx)`.
- Dependencies/integration: lightweight header for consumers in perf unwind/callchain code.
- Risks/study notes: the declaration uses parameter name `user_idx` while the implementation uses `usr_idx`; only names differ, not the ABI.

## `sources/bpf-next/tools/perf/util/auxtrace.c`
- Purpose: generic AUX area tracing runtime for perf. It handles AUX mmap setup/readout, queueing/indexing of AUX buffers, heap-based time ordering, common itrace option parsing, auxtrace-type dispatch, auxtrace error formatting, and address-filter parsing.
- Important symbols: `auxtrace_synth_id_range_start()`, queue APIs (`auxtrace_queues__*`), heap APIs (`auxtrace_heap__*`), mmap readers (`auxtrace_mmap__read*`), auxtrace info dispatch in `perf_event__process_auxtrace_info()`, itrace parser `itrace_do_parse_synth_opts()`, and address-filter resolver `auxtrace_parse_filters()`.
- Dependencies: central glue for perf’s decoders (`intel-pt`, `intel-bts`, `cs-etm`, `arm-spe`, `hisi-ptt`, `s390-cpumsf`, `powerpc-vpadtl`), plus evlist/evsel/session/PMU/symbol/DSO infrastructure and kernel ABI types.
- Integration role: every AUX decoder plugs into the `struct auxtrace` callback table defined in `auxtrace.h`; this file provides the shared transport, buffering, option handling, and event-dispatch scaffolding.
- Risks: `auxtrace_queues__grow()` replaces `queues->queue_array` with a new allocation but does not visibly free the old array, so growth appears to leak the old container; address-filter resolution touches live system state (`/proc/kallsyms`, DSO symbol tables), so behavior depends on permissions and symbol availability; 32-bit compat AUX head/tail handling is careful but still constrained by >4GiB monotonic counters.
- Study notes: read in layers: `auxtrace.h` contracts first, then queue/buffer flow, then mmap readout, then itrace option parsing. The address-filter subsystem is logically separate from trace transport and can be studied independently.

## `sources/bpf-next/tools/perf/util/auxtrace.h`
- Purpose: declares the AUX trace framework types, callback contracts, queue/buffer/mmap structures, synth options, and helper APIs shared by all AUX decoders.
- Important symbols: `struct itrace_synth_opts`, `struct auxtrace`, `struct auxtrace_buffer`, `struct auxtrace_queue`, `struct auxtrace_queues`, `struct auxtrace_heap`, `struct auxtrace_mmap`, `struct auxtrace_record`, `struct addr_filter`, and the `enum auxtrace_type`.
- Configuration/dependencies: exposes user-facing itrace behavior (`branches`, `instructions`, `flc`, `llc`, `tlb`, `mem`, `timeless_decoding`, etc.) and inline compat helpers for AUX ring `head`/`tail` access.
- Integration role: this is the public contract used by both recorder-side PMU backends and decoder-side session processors.
- Risks/study notes: several structs encode cross-file ownership/lifetime rules informally; the inline head/tail helpers are architecture-sensitive and important for correctness on 32-bit userspace with 64-bit kernels.

## `sources/bpf-next/tools/perf/util/blake2s.c`
- Purpose: implements the core BLAKE2s compression, update, and finalization routines used as a hash/PRF utility.
- Important symbols: `blake2s_compress()`, `blake2s_update()`, `blake2s_final()`, the `G`/`ROUND` compression macros, and endian helpers `le32_to_cpu_array()` / `cpu_to_le32_array()`.
- Dependencies: relies on `blake2s.h` state layout and Linux endian/kernel macros such as `le32_to_cpu`, `cpu_to_le32`, `ARRAY_SIZE`, `DIV_ROUND_UP`, and `unlikely`.
- Integration role: standalone utility implementation; callers initialize state via the header helpers and use `update`/`final` here.
- Risks/study notes: this file assumes the caller enforces valid output/key lengths; `final()` zeroes the entire context after output, which is desirable for keying but relevant if callers expect reusable state.

## `sources/bpf-next/tools/perf/util/blake2s.h`
- Purpose: defines the BLAKE2s context, IV constants, and inline initialization helpers.
- Important symbols: `struct blake2s_ctx`, `BLAKE2S_BLOCK_SIZE`, IV enum constants, `__blake2s_init()`, `blake2s_init()`, `blake2s_init_key()`, plus declarations for `blake2s_update()` and `blake2s_final()`.
- Dependencies/integration: a compact utility header used by perf code needing a small software hash; initialization mirrors the BLAKE2s parameter block setup.
- Risks/study notes: no explicit bounds checks for `outlen` or `keylen` are present in the inline init path, so callers must supply valid algorithm parameters.

## `sources/bpf-next/tools/perf/util/block-info.c`
- Purpose: builds “program block” reports from annotation/branch cycle histograms and renders them through perf’s HPP/reporting infrastructure.
- Important symbols: `block_info__process_sym()` extracts block entries from `annotation->branch->cycles_hist`; `block_info__create_report()` materializes per-evsel block reports; HPP formatters such as `block_total_cycles_pct_entry()`, `block_range_entry()`, and `block_branch_counter_entry()` define output columns.
- Dependencies: tied to annotation data structures (`symbol__annotation`, `cyc_hist`, branch counters), hist infrastructure, HPP formatting, map/DSO/srcline lookup, and TUI/browser report paths.
- Integration role: converts low-level annotated branch-cycle data into user-facing sorted block reports for `perf report`-style UIs.
- Risks: relies on annotation data being present and populated; `block_range_entry()` toggles `symbol_conf.addr2line_disable_warn` globally; `block_info__process_sym()` uses a static `addr_location`, which is fine for single-threaded reporting but not reentrant.
- Study notes: the core data path is annotation histogram -> `block_info` objects -> synthetic `hist_entry` block view -> HPP renderers.

## `sources/bpf-next/tools/perf/util/block-info.h`
- Purpose: declares the data model and public APIs for block-level report generation.
- Important symbols: `struct block_info`, `struct block_fmt`, `struct block_report`, column index enum `PERF_HPP_REPORT__BLOCK_*`, and APIs for report creation/freeing/browsing.
- Dependencies/integration: bridges annotation-derived block data into generic hist/HPP/UI subsystems.
- Risks/study notes: `struct block_info` stores raw pointers (`sym`, `br_cntr`, `evsel`) and therefore depends on surrounding object lifetimes remaining valid during report browsing.

## `sources/bpf-next/tools/perf/util/block-range.c`
- Purpose: maintains a global red-black tree of non-overlapping instruction ranges representing split/merged basic-block fragments and provides coverage lookup helpers.
- Important symbols: `block_range__find()` searches by address; `block_range__create()` inserts/splits/fills holes so a requested `[start, end]` range becomes exactly representable; `block_range__coverage()` normalizes per-range coverage against the symbol’s max coverage.
- Dependencies: uses Linux rbtree, `annotate.h`, and `symbol__annotation(sym)->branch` for coverage normalization.
- Integration role: supports block-level annotation by turning overlapping branch-derived ranges into a canonical disjoint range set.
- Risks: global singleton state (`block_ranges`) has no visible reset/free path here, so ranges accumulate for process lifetime; no locking is present; correctness depends on the split logic preserving ordering and inherited counters.
- Study notes: `block_range__create()` is the key routine; most of the file is careful tree surgery to maintain disjoint segments while preserving existing metadata.

## `sources/bpf-next/tools/perf/util/block-range.h`
- Purpose: declares the block-range tree node, iterator helpers, and public APIs.
- Important symbols: `struct block_range`, `struct block_range_iter`, inline iterator helpers (`block_range__next`, `block_range_iter__next`, `block_range_iter__valid`), and APIs `block_range__find()`, `block_range__create()`, `block_range__coverage()`.
- Dependencies/integration: lightweight structural contract for block-range users in annotation/reporting code.
- Risks/study notes: the API exposes mutable range nodes directly; callers can corrupt tree semantics if they modify `start/end` or flags incorrectly after insertion.

## `sources/bpf-next/tools/perf/util/bpf-event.c`
- Purpose: handles BPF-related perf events and synthesizes BPF sideband records (`PERF_RECORD_KSYMBOL`, `PERF_RECORD_BPF_EVENT`, optionally `PERF_RECORD_BPF_METADATA`) from live kernel BPF program state.
- Important symbols: `machine__process_bpf()` and `machine__process_bpf_event_load()` annotate kernel maps/DSOs for loaded programs; `perf_event__synthesize_one_bpf_prog()` extracts `bpf_prog_info` and emits synthetic records; metadata support centers on `bpf_metadata_create()` and `synthesize_perf_record_bpf_metadata()`.
- Dependencies: depends on libbpf/BTF APIs, perf environment storage (`perf_env__insert_bpf_prog_info`, BTF caches), kernel kallsyms parsing, and synthetic event delivery helpers.
- Integration role: connects live kernel BPF program metadata to perf’s symbolization/annotation pipeline so JITed BPF code can appear as named synthetic symbols and carry extra metadata.
- Risks: strong kernel/libbpf feature dependence; duplicate sideband races are explicitly handled by ignoring duplicate env insertions; BPF metadata extraction only works when the program exposes specially named `.rodata` variables with `bpf_metadata_` prefix and when string-capable libbpf support is compiled in.
- Study notes: separate the two concerns: normal BPF program symbol synthesis and optional metadata synthesis. The latter is guarded by `HAVE_LIBBPF_STRINGS_SUPPORT` and is orthogonal to basic ksymbol generation.

## `sources/bpf-next/tools/perf/util/bpf-event.h`
- Purpose: declares BPF perf-event processing helpers and the in-memory containers used to cache BPF program info and metadata.
- Important symbols: `struct bpf_metadata`, `struct bpf_prog_info_node`, `struct btf_node`, plus feature-gated APIs `machine__process_bpf()`, `evlist__add_bpf_sb_event()`, `__bpf_event__print_bpf_prog_info()`, `bpf_metadata_free()`.
- Dependencies/integration: uses compile-time `HAVE_LIBBPF_SUPPORT` to provide either real declarations or no-op stubs.
- Risks/study notes: callers must account for the feature-gated stub behavior when perf is built without libbpf.

## `sources/bpf-next/tools/perf/util/bpf-filter.c`
- Purpose: parses user filter expressions and attaches a fixed BPF sample-filter program that evaluates those expressions inside the kernel to accept/drop perf samples.
- Important symbols: `sample_table` maps filter terms to required `PERF_SAMPLE_*` bits and user hints; `get_filter_entries()` linearizes parsed expressions into `perf_bpf_filter_entry[]`; `perf_bpf_filter__prepare()` chooses between a private skeleton instance and a shared pinned-object path; `perf_bpf_filter__pin()` / `__unpin()` manage the shared BPF filesystem deployment.
- Dependencies: depends on libbpf/BPF skeletons (`sample_filter_bpf`), the flex/bison parser outputs, perf `evsel` fd matrices, thread maps, procfs TGID lookup, capability checks, and pinned BPF filesystem objects.
- Integration role: this is perf’s kernel-side sample filtering mechanism. It pushes predicate evaluation out of userspace and tracks dropped samples via a BPF map.
- Risks: GROUP expressions are supported but nesting is explicitly not; shared pinned mode is global and keyed through mutable BPF maps (`filters`, `event_hash`, `idx_hash`, `dropped`); non-root per-thread mode depends on reading `/proc/<tid>/status` and may miss dead threads; cleanup is global via `pinned_filters`, so ownership is process-wide rather than per-evsel.
- Study notes: the two execution modes matter most. Root/system-wide use loads a private program/map set; non-root no-CPU-target use reuses pinned shared objects and allocates an index into shared maps.

## `sources/bpf-next/tools/perf/util/bpf-filter.h`
- Purpose: declares the parsed filter expression structure and the public BPF filter lifecycle APIs.
- Important symbols: `struct perf_bpf_filter_expr`, `PERF_BPF_FILTER_PIN_PATH`, and feature-gated APIs for parse/prepare/destroy/lost-count/pin/unpin.
- Dependencies/integration: binds the parser, skeleton, and evsel attachment paths behind a small API surface.
- Risks/study notes: without `HAVE_BPF_SKEL`, most operations become `-EOPNOTSUPP`; callers need to handle that explicitly.

## `sources/bpf-next/tools/perf/util/bpf-trace-summary.c`
- Purpose: collects syscall timing summaries via an attached BPF skeleton and prints aggregated stats by CPU, thread, or cgroup.
- Important symbols: global `skel` and `cgroups`; lifecycle functions `trace_prepare_bpf_summary()`, `trace_start_bpf_summary()`, `trace_end_bpf_summary()`, `trace_cleanup_bpf_summary()`; aggregation helpers `update_*_stats()` and printers `print_*_stats()`.
- Dependencies: depends on the `syscall_summary_bpf` skeleton, perf trace mode enums, cgroup helpers, syscall name tables, a hashmap utility, and Linux time conversions.
- Integration role: provides the summary backend for a trace mode that wants aggregate syscall latency/error stats rather than per-event streaming output.
- Risks: global singleton state means only one active summary context is assumed; cgroup mode depends on cgroup discovery having succeeded; `rel_stddev()` divides by the computed average, so zero-time edge cases would be numerically awkward.
- Study notes: the BPF map stores raw per-key syscall stats; userspace reshapes that into `syscall_data` arrays and sorts by `total_time` before printing.

## `sources/bpf-next/tools/perf/util/bpf-utils.c`
- Purpose: fetches selected variable-length arrays from `bpf_prog_info` into one contiguous `perf_bpil` allocation and converts between absolute pointers and file-storable offsets.
- Important symbols: `bpil_array_desc[]` describes each fetchable `bpf_prog_info` array; `get_bpf_prog_info_linear()` performs the two-pass size/query/fill/verify flow; `bpil_addr_to_offs()` and `bpil_offs_to_addr()` translate array pointers for serialization.
- Dependencies: depends on libbpf `bpf_obj_get_info_by_fd()`, kernel `bpf_prog_info` layout, and perf debug/warning helpers.
- Integration role: this utility underpins BPF event synthesis/storage by turning kernel-owned scattered metadata into a stable self-contained blob.
- Risks: correctness assumes kernel-reported counts/sizes remain stable across the two info queries; the code validates that and fails on mismatch, which is good defensive behavior.
- Study notes: this file is mostly ABI marshaling. The key concept is that the `perf_bpil` blob is designed to be written to disk and later reconstructed by converting stored offsets back to addresses.

## `sources/bpf-next/tools/perf/util/bpf-utils.h`
- Purpose: declares the contiguous `bpf_prog_info` blob format and helper APIs, with feature gating on libbpf availability/version.
- Important symbols: `ptr_to_u64`, `LIBBPF_CURRENT_VERSION_GEQ`, optional `HAVE_LIBBPF_STRINGS_SUPPORT`, `enum perf_bpil_array_types`, `struct perf_bpil`, and the `get_bpf_prog_info_linear()` / `bpil_*` helpers.
- Dependencies/integration: documents how perf serializes BPF program info arrays and rehydrates them later.
- Risks/study notes: array-type enum ordering must match the descriptor table in `bpf-utils.c`; the header comments are useful because they describe the intended file-format usage, not just the C API.
