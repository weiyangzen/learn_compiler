## `sources/bpf-next/tools/perf/util/llvm.c`
- Purpose: optional LLVM-backed helpers for `perf annotate`: source lookup via `llvm__addr2line()` and instruction disassembly via `symbol__disassemble_llvm()`.
- Important symbols/config:
  - `HAVE_LIBLLVM_SUPPORT` gates the entire implementation.
  - `llvm__addr2line()` wraps external `llvm_addr2line()` and converts returned inline frames into perf `inline_node` entries with `new_inline_sym()` and `inline_list__append()`.
  - `init_llvm()` performs one-time `LLVMInitializeAll*()` setup.
  - `symbol_lookup_callback()` does not resolve names directly; it captures branch and PC-relative load target addresses into `symbol_lookup_storage`.
  - `symbol__disassemble_llvm()` reads code with `dso__read_symbol()`, creates an LLVM disassembler from arch/triple info, applies style options, disassembles instruction-by-instruction, and appends annotation lines.
- Dependencies: perf annotation/symbol/map/DSO/srcline infrastructure, `llvm-c` disassembler APIs, plus helper functions like `llvm_name_for_code()` and `llvm_name_for_data()`.
- Integration role: this is a fallback/alternative disassembly path when external `objdump` is not requested; it enriches annotated assembly with source lines and symbolic branch/data comments.
- Risks:
  - Behavior degrades to `-1` without LLVM linkage.
  - Inline unwind failure path returns `0` after append failure, which may look like “no inlines” rather than a hard error.
  - Arch handling is selective: x86 gets explicit triplets, others rely on `args->arch->name` and limited feature handling.
- Study notes: trace the data flow `dso__read_symbol()` -> `LLVMDisasmInstruction()` -> `disasm_line__new()` -> `annotation_line__add()`; the callback-based branch/data annotation is the key LLVM-specific detail.

## `sources/bpf-next/tools/perf/util/llvm.h`
- Purpose: public interface for LLVM-based addr2line and disassembly helpers.
- Important symbols:
  - `llvm__addr2line(...)`
  - `symbol__disassemble_llvm(...)`
- Dependencies: forward declarations only; concrete implementation lives in `llvm.c`.
- Integration role: isolates LLVM support behind a small API so callers can compile regardless of backend choice.
- Risks: none in the header itself beyond API coupling to perf-specific types like `struct inline_node` and `struct annotate_args`.
- Study notes: use this header to find all perf call sites that opt into LLVM instead of binutils-based tooling.

## `sources/bpf-next/tools/perf/util/lock-contention.c`
- Purpose: utility support for lock contention analysis, mainly callstack filtering and lock-stat hash lookup/allocation.
- Important symbols/config:
  - Global `callstack_filters` list stores substrings parsed by `parse_call_stack()`.
  - `lockhash_table` is a global hash table indexed by `LOCKHASH_BITS`.
  - `lock_stat_find()` and `lock_stat_findnew()` locate or create `struct lock_stat` records keyed by lock address.
  - `match_callstack_filter()` resolves kernel symbols per callchain IP and matches any configured substring.
- Dependencies: `machine__find_kernel_symbol()`, perf env arch detection, Linux list/hlist/hash helpers.
- Integration role: feeds higher-level lock contention reporting with filtering and per-lock aggregation state.
- Risks:
  - `parse_call_stack()` accepts comma or space separated tokens and stores raw substrings, so matching is broad.
  - `match_callstack_filter()` only resolves kernel symbols; unresolved frames are skipped silently.
  - PowerPC-specific zero-frame handling is hard-coded and architecture-sensitive.
- Study notes: the filter model is “substring anywhere in kernel symbol name,” not exact symbol identity.

## `sources/bpf-next/tools/perf/util/lock-contention.h`
- Purpose: shared types/constants/APIs for lock contention tooling.
- Important symbols/config:
  - Core state types: `lock_filter`, `lock_delay`, `lock_stat`, `lock_seq_stat`, `thread_stat`, `lock_contention`.
  - Constants: sequence states, `MAX_LOCK_DEPTH`, `LOCKHASH_BITS/SIZE`, `CONTENTION_STACK_DEPTH/SKIP`, `LCB_F_*` trace flags.
  - Optional BPF skeleton entry points are gated by `HAVE_BPF_SKEL`; stub inline no-op versions exist otherwise.
- Dependencies: Linux list/rbtree types plus forward declarations for perf structures.
- Integration role: central schema tying event readers, BPF collection, filtering, and report generation together.
- Risks:
  - Several fields are raw pointers/arrays with ownership outside the header; lifecycle discipline matters.
  - Stubbed no-op functions under `!HAVE_BPF_SKEL` can hide missing feature support unless callers validate behavior.
- Study notes: `lock_stat` is the main aggregation payload; `lock_contention` is the runtime/session object.

## `sources/bpf-next/tools/perf/util/lzma.c`
- Purpose: `.xz`/LZMA decompression helpers for perf.
- Important symbols/config:
  - `BUFSIZE` is fixed at 8192 for both input and output buffers.
  - `lzma_decompress_stream_to_file()` streams from `FILE*` to an output fd using `lzma_stream_decoder()` and `lzma_code()`.
  - `lzma_decompress_to_file()` is the filename wrapper.
  - `lzma_is_compressed()` checks the XZ magic header.
- Dependencies: liblzma, `writen()` from internal lib helpers, perf debug logging.
- Integration role: lets perf transparently inflate compressed artifacts into file descriptors.
- Risks:
  - All writes are blocking and fully materialized; no partial-output recovery on failure.
  - Magic-byte detection only recognizes XZ framing, not arbitrary LZMA encodings.
- Study notes: the code is straight streaming I/O; focus on `action` switching to `LZMA_FINISH` at EOF and on the explicit buffer flush when `avail_out == 0` or stream end.

## `sources/bpf-next/tools/perf/util/machine.c`
- Purpose: one of perf’s core runtime modules for machine/thread/DSO/map lifecycle, perf event ingestion, kernel map construction, and callchain/memory-symbol resolution.
- Important symbols/config:
  - Machine lifecycle: `machine__init()`, `machine__exit()`, `machine__new_host()`, `machine__new_live()`, `machine__new_kallsyms()`, `machines__add/find/findnew`.
  - Event processing: `machine__process_*` handlers for `COMM`, `MMAP/MMAP2`, `FORK/EXIT`, `KSYMBOL`, `TEXT_POKE`, namespaces, cgroups, AUX, switch, lost samples; `machine__process_event()` dispatches by record type.
  - Kernel mapping: `machine__create_kernel_maps()`, module discovery, kallsyms loading, guest kernel handling, x86_64 entry trampoline mapping, extra kernel maps.
  - Resolution: `sample__resolve_mem()`, `sample__resolve_bstack()`, `__thread__resolve_callchain()` and many helpers for LBR stitching, inline expansion, srcline lookup, unwind integration.
  - State helpers: current TID per CPU, kernel-vs-user cpumode correction, lock-function range caching.
- Dependencies: nearly every major perf util subsystem: `maps`, `dso`, `thread`, `symbol`, `perf_env`, synthetic events, unwind backends, BPF events, callchain cursor, cgroup handling, filesystem parsing.
- Integration role: this is the glue between raw perf records and symbolic analysis. It builds address spaces, keeps thread state consistent, and translates samples into symbolized callchains and memory references.
- Risks:
  - High complexity and many partially ordered event assumptions; out-of-order/lost events are explicitly tolerated but can leave degraded state.
  - Guest/host/kernel/module handling is full of environment-dependent branches and optional data sources (`/proc/kallsyms`, `/proc/modules`, guest mounts, build-id tables).
  - Callchain resolution mixes LBR, branch callstacks, inline expansion, srclines, unwinders, and arch quirks; regressions are likely here.
  - `machine__init()` returns `0` even on error after cleanup, which is unusual and worth verifying against callers.
- Study notes: break study into three slices: machine/container state, event ingestion, and callchain resolution. For callchains, follow `thread__resolve_callchain_sample()` and `resolve_lbr_callchain_sample()` separately.

## `sources/bpf-next/tools/perf/util/machine.h`
- Purpose: public API and core `struct machine` / `struct machines` definitions.
- Important symbols/config:
  - `HOST_KERNEL_ID` and `DEFAULT_GUEST_KERNEL_ID` identify host vs guest machines.
  - `struct machine` stores thread tree, DSOs, kernel maps, env, parallelism, per-CPU current TIDs, cached lock/sched text ranges, and guest/host metadata.
  - Exposes event handlers, machine/machines lifecycle, callchain and mem resolution APIs, DSO/map iteration, kernel map creation, and helpers like `machine__kernel_ip()`.
- Dependencies: `maps.h`, `dsos.h`, `threads.h`, plus many forward declarations.
- Integration role: the central contract other perf subsystems use to create machines, process records, and resolve addresses.
- Risks: header exposes a large mutable struct, so many subsystems can couple directly to internal fields.
- Study notes: the inline helpers around kernel maps and cpumode are used heavily across perf; memorize those first.

## `sources/bpf-next/tools/perf/util/map.c`
- Purpose: implementation of individual memory map objects that bridge runtime virtual addresses to DSOs and symbols.
- Important symbols/config:
  - Constructors: `map__new()` for user/process mappings, `map__new2()` for kernel/module/vmlinux-style maps with deferred bounds.
  - Address conversions: `map__dso_map_ip()`, `map__rip_2objdump()`, `map__objdump_2mem()`, `map__objdump_2rip()`.
  - Classification helpers: `__map__is_kernel()`, `__map__is_extra_kernel_map()`, `__map__is_bpf_prog()`, `__map__is_bpf_image()`, `__map__is_ool()`.
  - Symbol loading/lookup: `map__load()`, `map__find_symbol*()`, `map__fixup_start/end()`.
- Dependencies: DSO and machine lookup, namespace info, thread namespace context, VDSO helpers, symbol/srcline layers.
- Integration role: every symbol lookup goes through maps to convert memory addresses into DSO-relative coordinates and to lazily load symbol tables.
- Risks:
  - Environment-rewriting logic for Android libs, anonymous executable mappings, and VDSO is subtle and path-dependent.
  - `map__load()` logs and returns degraded states rather than propagating fatal errors.
  - Kernel entry trampoline special-casing in `map__rip_2objdump()` can surprise readers expecting purely local map arithmetic.
- Study notes: understand the distinction between mapping types `DSO` vs `IDENTITY`; many later calculations depend on that choice.

## `sources/bpf-next/tools/perf/util/map.h`
- Purpose: public map API plus lightweight inline address-conversion and property helpers.
- Important symbols/config:
  - `enum mapping_type` distinguishes DSO-relative and identity mappings.
  - `DECLARE_RC_STRUCT(map)` shows persisted fields: start/end/pgoff/reloc, DSO pointer, refcount, prot/flags, status bits.
  - Inline helpers for start/end/pgoff/reloc, `map__map_ip()` / `map__unmap_ip()`, setters, and classification.
  - Macros for iterating symbols by name.
- Dependencies: refcounting, rc-check helpers, DSO/symbol/thread forward declarations.
- Integration role: defines the primitive abstraction used by `maps`, `machine`, callchain, and annotation code.
- Risks: callers must respect reference counting and mapping semantics; confusing `map__map_ip()` with `map__unmap_ip()` is an easy bug class.
- Study notes: `map__dso_map_ip()` vs `map__rip_2objdump()` is the key distinction: one is pure map math, the other adapts to object-file conventions.

## `sources/bpf-next/tools/perf/util/map_symbol.c`
- Purpose: small ownership helpers for `(thread,map,symbol)` tuples and address-augmented variants.
- Important symbols:
  - `map_symbol__exit()` / `addr_map_symbol__exit()` release held `thread` and `map` references.
  - `map_symbol__copy()` / `addr_map_symbol__copy()` duplicate the retained references and value fields.
- Dependencies: `thread__get/zput`, `map__get/zput`.
- Integration role: these helpers are used throughout callchain, mem-info, and stitching code to avoid leaking map/thread references.
- Risks: `sym` is copied shallowly; lifetime is assumed to be governed by the owning DSO/map, not by `map_symbol`.
- Study notes: this file is simple but important because many higher-level structs embed `map_symbol` by value.

## `sources/bpf-next/tools/perf/util/map_symbol.h`
- Purpose: declarations for symbolized address tuples.
- Important symbols:
  - `struct map_symbol { thread, map, sym }`
  - `struct addr_map_symbol { map_symbol + addr/al_addr/al_level/phys_addr/data_page_size }`
- Dependencies: only forward declarations plus `u64`.
- Integration role: common transport type for resolved sample IPs, memory addresses, branches, and unwind output.
- Risks: ownership is non-obvious without the `.c` helpers; users must know when references are borrowed vs retained.
- Study notes: `addr` is the original sampled address; `al_addr` is the translated address used for lookup.

## `sources/bpf-next/tools/perf/util/maps.c`
- Purpose: container and algorithms for sets of `struct map` objects, including locking, sorting, lookup, overlap repair, copying, and iteration.
- Important symbols/config:
  - `DECLARE_RC_STRUCT(maps)` stores sorted arrays by address and optionally by name, per-machine pointer, unwind backend state, refcount, and sort-status flags.
  - Core operations: `maps__insert()`, `maps__remove()`, `maps__find()`, `maps__find_by_name()`, `maps__find_symbol()`, `maps__copy_from()`.
  - Overlap handling: `maps__fixup_overlap_and_insert()` and `maps__merge_in()` split/replace/remove conflicting ranges.
  - Maintenance: `maps__fixup_end()`, `maps__load_first()`, `maps__for_each_map()`.
- Dependencies: `map`, `dso`, `thread`, rwsem locking, optional unwind/libdw integration, rc-check.
- Integration role: represents a process or kernel address space and provides the fast lookup foundation used by machines, callchain resolution, and symbolization.
- Risks:
  - Sorting/iteration has documented races: inserts can happen between write-lock sort and later read-lock iteration.
  - The overlap-fixup logic is complex and intentionally mutates/splits maps in place; correctness depends on ordering invariants.
  - Name-sorted array is optional and can be dropped on allocation failure, changing lookup performance characteristics.
- Study notes: read the “Locking/sorting note” first; then focus on `maps__find()` and `__maps__fixup_overlap_and_insert()` as the two most consequential code paths.

## `sources/bpf-next/tools/perf/util/maps.h`
- Purpose: public API for map collections and kernel-map metadata.
- Important symbols/config:
  - `struct kmap` adds kernel-only metadata: relocation symbol, owning `maps`, and display name.
  - Exposes lifecycle, lookup, insertion/removal, overlap repair, merge, and iteration helpers for `struct maps`.
  - `KMAP_NAME_LEN` defines fixed storage for extra-kernel map naming.
- Dependencies: map/machine forward declarations and optional unwind types.
- Integration role: surface area used by `machine.c` and many resolvers to manage address spaces.
- Risks: callers must honor reference-counted ownership on returned maps and `maps` objects.
- Study notes: pair with `map.h`; `maps` is the collection, `map` is the element.

## `sources/bpf-next/tools/perf/util/mem-events.c`
- Purpose: perf memory-event configuration, support probing, CLI event-string generation, and decoding/formatting of sampled memory data-source fields.
- Important symbols/config:
  - Global defaults: `perf_mem_events__loads_ldlat = 30`, `perf_mem_events[]`, and `perf_mem_record[]`.
  - PMU discovery/config: `perf_mem_events_find_pmu()`, `perf_pmu__mem_events_num_mem_pmus()`, `perf_pmu__mem_events_parse()`, `perf_pmu__mem_events_init()`, `perf_mem_events__record_args()`.
  - Formatting helpers: `perf_mem__op/lvl/snp/tlb/lck/blk_scnprintf()` and `perf_script__meminfo_scnprintf()`.
  - Statistics decoding: `c2c_decode_stats()` and `c2c_add_stats()`.
  - Histogram bucketing: `mem_stat_index()` and `mem_stat_name()`.
- Dependencies: PMU/PMU-scan APIs, sysfs layout, CPU maps, `mem_info`, `union perf_mem_data_src`, symbolized memory info.
- Integration role: turns PMU-specific memory events into recordable `-e` arguments and later turns `data_src` bitfields into readable output and cache-to-cache stats.
- Risks:
  - Support detection is filesystem-driven and PMU-layout-dependent.
  - Global `perf_mem_record[]` state is process-wide, not per-session.
  - `perf_pmu__mem_events_init()` returns `-ENOENT` if any scanned mem PMU init fails, which may be stricter than expected.
- Study notes: split this file into two halves mentally: event selection/probing at the top, and decode/pretty-print/statistics at the bottom.

## `sources/bpf-next/tools/perf/util/mem-events.h`
- Purpose: declarations for memory-event descriptors, record flags, formatting helpers, C2C stats, and memory-stat bucketing enums.
- Important symbols/config:
  - `struct perf_mem_event`
  - `PERF_MEM_EVENTS__*` indices
  - `struct c2c_stats`
  - `enum mem_stat_type` and the related per-dimension bucket enums
- Dependencies: perf PMU/event/mem-info types via forward declarations.
- Integration role: shared contract for perf mem recording and reporting components.
- Risks: globally exposed mutable arrays (`perf_mem_events`, `perf_mem_record`) make shared state visible across the subsystem.
- Study notes: use the enums here to interpret the switch tables in `mem-events.c`.

## `sources/bpf-next/tools/perf/util/mem-info.c`
- Purpose: reference-counted lifecycle management for `struct mem_info`.
- Important symbols:
  - `mem_info__new()`, `mem_info__get()`, `mem_info__put()`, `mem_info__clone()`.
  - `mem_info__put()` frees embedded `addr_map_symbol` references before releasing the container.
- Dependencies: `map_symbol` copy/exit helpers and rc-check/refcount primitives.
- Integration role: memory samples keep both instruction and data address resolutions plus `perf_mem_data_src`; this file owns that bundle.
- Risks: clone is shallow for symbol pointers but safe for map/thread references; correctness relies on DSO/map lifetime.
- Study notes: very small file; the main thing to remember is that both embedded address tuples are ownership-bearing.

## `sources/bpf-next/tools/perf/util/mem-info.h`
- Purpose: public definition of refcounted `struct mem_info`.
- Important symbols/config:
  - `DECLARE_RC_STRUCT(mem_info)` fields: `iaddr`, `daddr`, `data_src`, `refcnt`.
  - Inline accessors for the two address tuples and the `data_src`.
- Dependencies: Linux perf-event header for `union perf_mem_data_src`, `map_symbol.h`, rc-check.
- Integration role: passed around anywhere a sample’s instruction/data-memory relationship must be preserved.
- Risks: as with other rc structs, consumers must pair `get/put`.
- Study notes: `iaddr` is instruction-side context, `daddr` is data-side context.

## `sources/bpf-next/tools/perf/util/mem2node.c`
- Purpose: build and query a physical-address to NUMA-node map from `perf_env` memory-node bitmaps.
- Important symbols/config:
  - Internal `phys_entry { start, end, node }` RB-tree nodes.
  - `mem2node__init()` flattens node bitmaps into sorted physical ranges, merges adjacent blocks on the same node, and inserts them into an RB tree.
  - `mem2node__node()` searches the tree for the node owning a physical address.
- Dependencies: `perf_env` memory topology (`memory_nodes`, `memory_bsize`), Linux bitmap helpers, RB-tree utilities.
- Integration role: lets analysis map sampled physical addresses back to NUMA nodes.
- Risks:
  - Assumes bitmap walk order already yields sorted ranges, which is true for the current representation but implicit.
  - `cnt` exists in the header but is never updated here.
  - Warning path around zero entries suggests environment/kernel feature dependence.
- Study notes: the interesting part is the compaction step before tree insertion; it reduces per-block entries into contiguous node-owned ranges.

## `sources/bpf-next/tools/perf/util/mem2node.h`
- Purpose: public interface for NUMA-node lookup by physical address.
- Important symbols:
  - `struct mem2node { root, entries, cnt }`
  - `mem2node__init()`, `mem2node__exit()`, `mem2node__node()`
- Dependencies: RB-tree and integer types, plus forward declarations.
- Integration role: lightweight lookup service for consumers of physical-address-resolved samples.
- Risks: `cnt` appears unused in the visible implementation.
- Study notes: ownership is simple: `entries` is a single backing allocation freed by `mem2node__exit()`.

## `sources/bpf-next/tools/perf/util/memswap.c`
- Purpose: byte-swap helpers for in-place memory buffers.
- Important symbols:
  - `mem_bswap_32(void *src, int byte_size)`
  - `mem_bswap_64(void *src, int byte_size)`
- Dependencies: `<byteswap.h>` and Linux integer types.
- Integration role: low-level utility for endian conversion of raw memory blocks.
- Risks:
  - No alignment or remainder checks; callers must provide sizes compatible with 32-bit or 64-bit element widths.
  - Operates in place, so aliasing/shared-buffer expectations matter.
- Study notes: intentionally minimal; correctness depends almost entirely on caller discipline.

## `sources/bpf-next/tools/perf/util/memswap.h`
- Purpose: declarations for byte-swap helpers and a small union used for 64-bit/32-bit reinterpretation.
- Important symbols:
  - `union u64_swap`
  - `mem_bswap_64()`, `mem_bswap_32()`
- Dependencies: Linux integer types.
- Integration role: header-only surface for endian-fixup utilities.
- Risks: none in the header itself; `union u64_swap` is only a convenience type.
- Study notes: pair this with call sites that need cross-endian sample decoding or binary tooling compatibility.
