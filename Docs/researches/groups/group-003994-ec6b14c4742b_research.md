## `sources/bpf-next/lib/zstd/decompress/zstd_decompress_block.c`
- Purpose: core compressed-block decoder for kernel zstd decompression. It parses literal sections, sequence headers, FSE/HUF tables, executes LZ-style sequences, and maintains decompression window continuity and dictionary interaction.
- Important symbols: `ZSTD_getcBlockSize()` parses 3-byte block headers; `ZSTD_decodeLiteralsBlock()` handles `set_repeat`, `set_compressed`, `set_basic`, and `set_rle` literal encodings; `ZSTD_buildFSETable()` and `ZSTD_decodeSeqHeaders()` construct sequence decoders; `ZSTD_decodeSequence()` decodes one `{litLength, matchLength, offset}` triple; `ZSTD_execSequence*()` copies literals/matches with overlap and ext-dict handling; `ZSTD_decompressBlock_internal()` is the main dispatcher.
- Configuration/perf knobs: compile-time switches `ZSTD_FORCE_DECOMPRESS_SEQUENCES_SHORT` and `..._LONG`; `DYNAMIC_BMI2` selects BMI2-specialized paths; `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION` enables sequence assertions; x86-64 inline asm alignment and AArch64 prefetch/copy hacks target decoder throughput; `ddictIsCold` and long-offset heuristics choose the prefetching decoder.
- Dependencies: heavy use of `../common/*` primitives (`BIT_*`, `FSE_*`, `HUF_*`, `MEM_*`, `ZSTD_wildcopy`, `PREFETCH_*`), plus `ZSTD_DCtx` and tables from `zstd_decompress_internal.h`. It also relies on dictionary/window fields like `prefixStart`, `virtualStart`, `dictEnd`, and entropy state in `dctx`.
- Integration role: this is the hot path beneath higher-level frame/stream decompression. `ZSTD_decompressBlock()` wraps the deprecated internal entrypoint for ABI compatibility; `zstd_decompress_sources.h` later folds this file into a single kernel decompression translation unit.
- Risks: dense pointer arithmetic and intentional overread/overwrite allowances (`WILDCOPY_OVERLENGTH`) make correctness rely on exact bounds checks; split literal-buffer mode is delicate because output can overtake literal storage; long-offset decoding differs on 32-bit vs 64-bit; behavior is highly macro- and architecture-dependent, so small changes can cause silent perf or safety regressions.
- Study notes: trace the pipeline as block header -> literals -> seq headers/FSE tables -> sequence loop -> trailing literals. Pay special attention to `litBufferLocation` transitions (`ZSTD_in_dst`, `ZSTD_not_in_dst`, `ZSTD_split`) and to how rep offsets are updated across sequences and blocks.

## `sources/bpf-next/lib/zstd/decompress/zstd_decompress_block.h`
- Purpose: internal interface for block decompression support code.
- Important symbols: `streaming_operation` tells literal-buffer allocation whether output can overlap future window history; `ZSTD_decompressBlock_internal()` exposes the main internal block decoder; `ZSTD_buildFSETable()` exposes table construction; `ZSTD_decompressBlock_deprecated()` avoids deprecation warnings when calling the legacy symbol.
- Dependencies: includes public-ish zstd types from `<linux/zstd.h>` and internal block / sequence types from `zstd_internal.h` and `zstd_decompress_internal.h`.
- Integration role: boundary between generic decompression code and the block decoder implementation in `zstd_decompress_block.c`.
- Risks: comments explicitly say `ZSTD_buildFSETable()` must be called only with validated parameters and aligned workspace, so callers own precondition enforcement.
- Study notes: this header is small but useful for understanding which block-decoder entry points are intended to be shared across the decompression subsystem.

## `sources/bpf-next/lib/zstd/decompress/zstd_decompress_internal.h`
- Purpose: shared internal decompression definitions: FSE base tables, workspace sizing, decoder context layout, and decompression-state enums.
- Important symbols: base/extra-bit arrays `LL_base`, `OF_base`, `OF_bits`, `ML_base`; `ZSTD_seqSymbol_header` and `ZSTD_seqSymbol`; `ZSTD_entropyDTables_t` holding LL/OF/ML FSE tables, HUF table, rep offsets, and workspace; `struct ZSTD_DCtx_s`, which carries entropy state, dictionary/window pointers, streaming buffers, literal scratch space, checksum state, and config flags like `ddictIsCold` and `disableHufAsm`.
- Configuration: `ZSTD_DECODER_INTERNAL_BUFFER` feeds `ZSTD_LITBUFFEREXTRASIZE`; `DYNAMIC_BMI2` optionally stores runtime CPU capability in `dctx->bmi2`; fuzz-only dictionary-tracing fields appear behind `FUZZING_BUILD_MODE_UNSAFE_FOR_PRODUCTION`.
- Dependencies: depends on common zstd constants (`MaxLL`, `LLFSELog`, `HUF_DECOMPRESS_WORKSPACE_SIZE_U32`, `WILDCOPY_OVERLENGTH`, etc.) from upstream common headers.
- Integration role: this file defines the in-memory ABI that block/frame decompression code shares. Most fields touched in `zstd_decompress_block.c` originate here.
- Risks: `ZSTD_DCtx_s` is large and stateful; incorrect initialization or stale fields would cross-contaminate blocks, frames, and dictionaries. Workspace arrays are reused for different purposes, so size assumptions matter.
- Study notes: treat `ZSTD_DCtx_s` as the map of the decompressor. The key subareas are entropy tables, window continuity pointers, streaming buffers, and literal-buffer management fields.

## `sources/bpf-next/lib/zstd/decompress_sources.h`
- Purpose: single-translation-unit aggregator for the kernel decompressor implementation.
- Important symbols/configuration: sets `#define ZSTD_DISABLE_ASM 1` before including all required `.c` files, explicitly disabling the asm Huffman path for this build mode.
- Dependencies: textual-includes common zstd support, decompression implementation files, and `zstd_decompress_module.c`.
- Integration role: used by `lib/decompress_unzstd.c` so early kernel decompression can embed all needed sources without separate linkage.
- Risks: textual inclusion means macro environment and symbol visibility are shared across all included sources; `ZSTD_DISABLE_ASM` changes code generation and performance characteristics.
- Study notes: this file explains why some decompression code is written to tolerate inclusion into a monolithic TU rather than only normal object-file builds.

## `sources/bpf-next/lib/zstd/zstd_common_module.c`
- Purpose: kernel module exporting zstd/common primitives used by both compression and decompression modules.
- Important symbols: exports `FSE_readNCount`, `HUF_readStats`, `HUF_readStats_wksp`, `ZSTD_isError`, `ZSTD_getErrorName`, and `ZSTD_getErrorCode`.
- Dependencies: includes kernel module infrastructure and common zstd headers; explicitly `#undef ZSTD_isError` before export because it is defined as a macro in `zstd_internal.h`.
- Integration role: shared symbol provider so compressor/decompressor modules can depend on one common module for table parsing and error reporting.
- Risks: macro/function duality around `ZSTD_isError` is easy to miss; exporting the wrong form would break linkage.
- Study notes: this is mostly module-plumbing, but it documents which low-level zstd helpers are considered cross-module ABI.

## `sources/bpf-next/lib/zstd/zstd_compress_module.c`
- Purpose: Linux-facing wrapper module around libzstd compression APIs.
- Important symbols: `zstd_cctx_init()` translates Linux `zstd_parameters` into a sequence of `ZSTD_CCtx_setParameter()` calls; exports helpers for compression levels, parameter derivation, workspace estimation, static/dynamic CCtx/CDict creation, one-shot compression, streaming compression, and external sequence producer registration.
- Configuration: special workspace-bound helpers register a `dummy_external_sequence_producer()` so sizing includes sequence-producer support; `pledged_src_size == 0` is translated to `ZSTD_CONTENTSIZE_UNKNOWN` for stream APIs.
- Dependencies: public kernel zstd API from `<linux/zstd.h>`, internal libzstd compression APIs, and kernel module/export infrastructure.
- Integration role: presents a stable kernel module surface while delegating real work to embedded libzstd. It is the compression-side analogue of `zstd_decompress_module.c`.
- Risks: wrapper initialization is strict and parameter-by-parameter; if libzstd adds/removes tunables, this adapter can drift. The external-sequence workspace calculations rely on registering a dummy producer with the same structural costs as a real one.
- Study notes: the file is mostly thin wrappers. The most nontrivial logic is context initialization and the workspace-bound variants for external sequence producers.

## `sources/bpf-next/lib/zstd/zstd_decompress_module.c`
- Purpose: Linux-facing wrapper module around libzstd decompression APIs and shared error helpers.
- Important symbols: exports `zstd_is_error`, `zstd_get_error_code`, `zstd_get_error_name`, workspace estimators, static/dynamic DCtx/DDict creation, one-shot decompression, streaming decompression, and frame-inspection helpers (`zstd_find_frame_compressed_size`, `zstd_get_frame_header`).
- Dependencies: kernel module infrastructure, `<linux/zstd.h>`, and `common/zstd_deps.h`.
- Integration role: module ABI for in-kernel users of decompression. The comment notes `zstd_compress` depends on `zstd_decompress`, so common helpers live here from the consumer’s perspective.
- Risks: wrappers are straightforward, but `zstd_init_dstream()` ignores its `max_window_size` argument except for API shape, so callers must not assume local validation here.
- Study notes: useful as the public entrypoint map from kernel APIs to underlying libzstd calls.

## `sources/bpf-next/mm/Kconfig`
- Purpose: top-level memory-management configuration menu for the kernel.
- Important configuration relevant to this subset: `ZSWAP` depends on `SWAP`, selects `CRYPTO` and `ZSMALLOC`; `ZSWAP` default compressor choice includes `ZSWAP_COMPRESSOR_DEFAULT_ZSTD` selecting `CRYPTO_ZSTD`; `ZSMALLOC`, `BALLOON`, `BALLOON_MIGRATION`, `MEMORY_HOTPLUG`, `MEMORY_FAILURE`, `TRANSPARENT_HUGEPAGE`, `MEMCG`, `USERFAULTFD`, and many allocator/debug options shape which `mm/` objects build.
- Dependencies: extensive `depends on`, `select`, and `choice` relationships wire MM features to architecture, debug, cgroup, swap, and crypto capabilities.
- Integration role: drives compilation of many files in `mm/Makefile` and feature paths in `balloon.c`, `bootmem_info.c`, and `bpf_memcontrol.c`.
- Risks: several symbols alter semantics, not just build presence. Examples in this subset include `CONFIG_BALLOON_MIGRATION` changing balloon page type/ops, `CONFIG_ZSWAP` selecting compression backends, and hotplug-related symbols affecting bootmem metadata lifetimes.
- Study notes: for this work item, follow `CONFIG_ZSWAP`, `CONFIG_ZSMALLOC`, `CONFIG_BALLOON`, `CONFIG_BALLOON_MIGRATION`, `CONFIG_HAVE_BOOTMEM_INFO_NODE`, `CONFIG_MEMCG`, and `CONFIG_BPF_SYSCALL` into the implementation files.

## `sources/bpf-next/mm/Kconfig.debug`
- Purpose: debug-focused MM configuration menu.
- Important configuration: `PAGE_EXTENSION`, `DEBUG_PAGEALLOC`, `SLUB_DEBUG`, `PAGE_OWNER`, `PAGE_TABLE_CHECK`, `PAGE_POISONING`, `DEBUG_PAGE_REF`, `DEBUG_KMEMLEAK`, and `PER_VMA_LOCK_STATS`. Several select shared MM infrastructure such as `PAGE_EXTENSION`, `STACKDEPOT`, `DEBUG_FS`, and `STACKTRACE`.
- Dependencies: tied to `DEBUG_KERNEL`, architecture capabilities, `MMU`, `SYSFS`, and sanitizer/debug subsystems.
- Integration role: toggles instrumentation and validation around allocator/page metadata behavior, which affects files listed in `mm/Makefile` and the runtime/debug surfaces around MM state.
- Risks: some options materially change runtime behavior or memory layout, not just diagnostics. `PAGE_EXTENSION` is especially important because other features depend on extra per-page storage.
- Study notes: cross-check this file with `mm/Makefile` because many of these configs directly add debug object files or disable sanitizers/coverage for them.

## `sources/bpf-next/mm/Makefile`
- Purpose: build orchestration for the Linux memory manager subtree.
- Important symbols/configuration: disables KASAN/KCSAN/KCOV on selected hot or noisy objects; sets `KCSAN_INSTRUMENT_BARRIERS := y`; composes `mmu-y` conditionally on `CONFIG_MMU`, `CONFIG_CROSS_MEMORY_ATTACH`, and `CONFIG_64BIT`; maps many `CONFIG_*` symbols to object inclusion.
- Integration role: directly determines whether this subset’s implementation files are built: `zswap.o` under `CONFIG_ZSWAP`, `zsmalloc.o` under `CONFIG_ZSMALLOC`, `balloon.o` under `CONFIG_BALLOON`, `bootmem_info.o` under `CONFIG_HAVE_BOOTMEM_INFO_NODE`, `bpf_memcontrol.o` under `CONFIG_BPF_SYSCALL && CONFIG_MEMCG`, `backing-dev.o` unconditionally.
- Risks: sanitizer/coverage exclusions mean bugs in these files may be less visible to tooling; object inclusion often depends on multiple config gates, so source presence does not imply runtime availability.
- Study notes: use this file as the ground truth for which Kconfig symbols matter for each MM source file and for why some subsystems are always present versus optional.

## `sources/bpf-next/mm/backing-dev.c`
- Purpose: core backing-device-info (BDI) implementation for writeback accounting, sysfs/debugfs exposure, registration, lifetime management, and optional cgroup writeback splitting.
- Important symbols: global registries `bdi_tree`, `bdi_list`, `bdi_wq`; debugfs stats helpers under `CONFIG_DEBUG_FS`; sysfs device attributes for readahead and dirty-limit ratios/bytes; `wb_init()/wb_shutdown()/wb_exit()` manage `struct bdi_writeback`; `bdi_init()/bdi_alloc()/bdi_register()/bdi_unregister()/bdi_put()` manage BDI lifetime and visibility.
- Configuration/dependencies: `CONFIG_DEBUG_FS` adds debugfs stats; `CONFIG_CGROUP_WRITEBACK` adds per-memcg/blkcg writeback instances, `cgwb_lock`, release workqueue, radix tree lookup/create, and offline cleanup logic; depends on block, cgroup, fs, writeback, device, RCU, and workqueue infrastructure.
- Integration role: infrastructure beneath inode/superblock writeback. It exports `noop_backing_dev_info`, `bdi_alloc`, `bdi_register`, `bdi_put`, `inode_to_bdi`, and related helpers used by other kernel subsystems.
- Risks: concurrency is central. Different locks/RCU domains protect different structures (`bdi_lock`, `cgwb_lock`, `wb->list_lock`, workqueue shutdown ordering). The cgroup writeback path mixes refs, RCU, radix trees, delayed work, and offline cleanup, so lifetime bugs would be subtle.
- Study notes: first separate the non-cgroup BDI lifecycle from the `CONFIG_CGROUP_WRITEBACK` extension. Then trace how a `bdi_writeback` becomes registered, visible, throttled/debuggable, and eventually shut down.

## `sources/bpf-next/mm/balloon.c`
- Purpose: common kernel support for memory balloon drivers, including optional migration of ballooned pages.
- Important symbols: `balloon_page_alloc()`, `balloon_page_enqueue()`, `balloon_page_dequeue()`, list-based batch helpers `balloon_page_list_enqueue()/dequeue()`, and internal helpers `balloon_page_insert()` / `balloon_page_finalize()`. Under `CONFIG_BALLOON_MIGRATION`, movable-page callbacks are `balloon_page_isolate()`, `balloon_page_putback()`, and `balloon_page_migrate()`.
- Configuration/dependencies: `CONFIG_BALLOON_MIGRATION` changes allocation GFP mask to movable highmem, marks pages with movable ops/private balloon pointer, registers `balloon_mops` via `core_initcall(balloon_init)`, and tracks `isolated_pages`.
- Integration role: shared backend for balloon drivers to remove/add guest pages while keeping VM accounting and migration semantics correct.
- Risks: global `balloon_pages_lock` serializes all balloon devices, and comments note the code does not expect many devices. Dequeue can return `NULL` temporarily due to compaction isolation; if both list and `isolated_pages` are empty when pages are expected, it calls `BUG()`. Migration path must keep managed page counts consistent across zones.
- Study notes: the key conceptual model is “inflated pages are offline pages tracked on a balloon-owned list”. Migration support works by temporarily isolating such pages and handing replacement pages back into the balloon list.

## `sources/bpf-next/mm/bootmem_info.c`
- Purpose: track boot-time metadata pages so reserved bootmem structures can later be released correctly, especially for memory hotplug-aware systems.
- Important symbols: `get_page_bootmem()` encodes bootmem owner info/type into `page->private` and bumps refcount; `put_page_bootmem()` validates bootmem type and frees the reserved page when the refcount drops to one; `register_page_bootmem_info_section()` tags `mem_section_usage` backing pages; `register_page_bootmem_info_node()` tags `pglist_data` pages and per-section metadata for a node.
- Dependencies: memblock/memory-hotplug internals, `mem_section`/SPARSEMEM helpers, `kmemleak_free_part_phys()`, and page-private encoding via `bootmem_type(page)`.
- Integration role: support code for systems that keep bootmem metadata alive after boot and need to account/release it safely when memory topology changes.
- Risks: correctness depends on tight encoding constraints in `page->private` (`type` in low 4 bits, `info` shifted above that). The code uses `BUG_ON()` for invalid type/range assumptions, so misuse is fatal.
- Study notes: the main thing to understand is that bootmem metadata pages are represented as reserved pages with extra typed ownership, not ordinary alloc/free objects.

## `sources/bpf-next/mm/bpf_memcontrol.c`
- Purpose: exposes memcg-related BPF kfuncs and registers them in BTF for BPF programs.
- Important symbols: acquisition/release helpers `bpf_get_root_mem_cgroup()`, `bpf_get_mem_cgroup()`, `bpf_put_mem_cgroup()`; read helpers `bpf_mem_cgroup_vm_events()`, `bpf_mem_cgroup_usage()`, `bpf_mem_cgroup_memory_events()`, `bpf_mem_cgroup_page_state()`; action helper `bpf_mem_cgroup_flush_stats()`. `BTF_ID_FLAGS` annotate acquire/release/nullability/RCU/sleepable semantics.
- Dependencies: memcg core (`root_mem_cgroup`, `css_tryget`, `page_counter_read`, `memcg_events`, `mem_cgroup_flush_stats`) and BPF kfunc registration APIs.
- Integration role: provides a typed, verifier-visible bridge from BPF programs to memory-cgroup state, registered for `BPF_PROG_TYPE_UNSPEC` at `late_initcall`.
- Risks: refcount/RCU semantics matter. `bpf_get_mem_cgroup()` may switch from another controller’s `css` to the memcg `css` under RCU, then takes a ref; callers must balance with `bpf_put_mem_cgroup()`. Some functions return `-1UL` on invalid enum/index rather than an error code object.
- Study notes: this file is a good example of kernel BPF API design: small wrappers, explicit ownership semantics in BTF metadata, and careful accommodation of cross-controller `css` inputs.
