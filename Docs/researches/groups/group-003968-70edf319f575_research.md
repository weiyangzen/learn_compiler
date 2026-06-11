## `sources/bpf-next/lib/crypto/x86/sha512-avx2-asm.S`
- Purpose: AVX2/BMI2 x86_64 SHA-512 block transform, exporting `sha512_transform_rorx(state, data, nblocks)` for block-wise digest updates.
- Important symbols: extensive register aliases for SHA state (`a`..`h`) and YMM schedule lanes (`Y_0`..`Y_3`); core macros `FOUR_ROUNDS_AND_SCHED` and `DO_4ROUNDS`; helper macros for byte-swap, state rotation, and `vpalignr`-style schedule extraction.
- Dependencies/configuration: includes `<linux/linkage.h>`; relies on AVX2 vector ops plus BMI2 `rorx`; uses mergeable rodata sections for `K512`, `PSHUFFLE_BYTE_FLIP_MASK`, and `MASK_YMM_LO`.
- Integration role: processes one 128-byte SHA-512 block at a time, preloads state from `struct sha512_block_state`, computes 80 rounds in 4-round chunks, accumulates back into state, and finishes with `vzeroupper` to avoid AVX/SSE transition penalties.
- Risks/study notes: correctness depends on exact calling convention, stack alignment, and register alias rotation; comments say “1 block at a time, 4 lanes per block”, meaning SIMD is used for schedule parallelism, not multiple independent messages; any change to frame layout or macro sequencing is high-risk.

## `sources/bpf-next/lib/crypto/x86/sha512-ssse3-asm.S`
- Purpose: SSSE3 x86_64 SHA-512 transform, exporting `sha512_transform_ssse3(state, data, nblocks)` as an older SIMD fallback.
- Important symbols: scalar round macro `SHA512_Round`, combined scheduler/round macro `SHA512_2Sched_2Round_sse`, stack arrays `W_t(i)` and `WK_2(i)` for the 80-word schedule and two-entry round staging.
- Dependencies/configuration: includes `<linux/linkage.h>`; uses SSSE3 `pshufb` for big-endian byte swapping and SSE integer ops for pairwise message-schedule generation; embeds `XMM_QWORD_BSWAP` and `K512`.
- Integration role: loads digest words, byte-swaps each 128-bit chunk of input, overlaps two-round scalar compression with two-word SIMD schedule generation, updates digest per block, and advances `msg`/`msglen`.
- Risks/study notes: stack footprint is larger than AVX2 because the whole schedule is materialized; the `.rept 80/2 + 1` structure intentionally lets the scheduler lead the round code by one iteration, which is easy to misread during maintenance.

## `sources/bpf-next/lib/crypto/x86/sha512.h`
- Purpose: x86 dispatch/wrapper layer for SHA-512 block functions.
- Important symbols: `DEFINE_STATIC_CALL(sha512_blocks_x86, sha512_blocks_generic)`, wrapper macro `DEFINE_X86_SHA512_FN`, exported wrappers `sha512_blocks_ssse3`, `sha512_blocks_avx`, `sha512_blocks_avx2`, and dispatcher `sha512_blocks`.
- Dependencies/configuration: depends on `<asm/fpu/api.h>` for `irq_fpu_usable()` and `kernel_fpu_begin/end()`, and `<linux/static_call.h>` for runtime patchable dispatch.
- Integration role: wraps assembly entry points with FPU-safe kernel usage and falls back to `sha512_blocks_generic` when SIMD state cannot be used; `sha512_mod_init_arch()` chooses AVX2+BMI2, else AVX, else SSSE3 at module init based on xfeatures and CPU flags.
- Risks/study notes: visible policy is “best implementation available but only when kernel FPU use is safe”; AVX path is referenced but not shown here, so only the dispatch contract is visible in this subset.

## `sources/bpf-next/lib/crypto/x86/sm3-avx-asm_64.S`
- Purpose: AVX/BMI2 x86_64 SM3 compression transform, exporting `sm3_transform_avx(state, data, nblocks)`.
- Important symbols: 64 round constants `K0..K63`, scalar round macros `R1`/`R2` built from `R`, logical macros `FF1/FF2` and `GG1/GG2`, and scheduling helpers `LOAD_W_XMM_*` plus `SCHED_W_*`.
- Dependencies/configuration: includes `<linux/linkage.h>` and `<asm/frame.h>`; uses AVX XMM operations and BMI2 `rorxl`; rodata contains `.Lbe32mask` for 32-bit word byte swapping.
- Integration role: loads 16 input words, byte-swaps and partially precalculates `W`/`W^W'` forms onto the stack, interleaves message expansion with all 64 SM3 rounds, XOR-folds the result into the chaining state, then loops over blocks.
- Risks/study notes: stack layout is part of the algorithm because expanded words are staged in ring-like regions (`IW_` and `XW_` address macros); final `vzeroall` and explicit zeroing stores suggest care about SIMD state and leftover schedule data.

## `sources/bpf-next/lib/crypto/x86/sm3.h`
- Purpose: x86 wrapper/dispatch layer for the AVX SM3 transform.
- Important symbols: `sm3_transform_avx`, wrapper `sm3_blocks_avx`, static call `sm3_blocks_x86`, generic dispatcher `sm3_blocks`, and init hook `sm3_mod_init_arch`.
- Dependencies/configuration: uses `<asm/fpu/api.h>` and `<linux/static_call.h>`; runtime guards require AVX, BMI2, and SSE/YMM xfeatures.
- Integration role: provides FPU-safe entry into assembly or falls back to `sm3_blocks_generic`; static call indirection makes the hot path a direct patched call after init.
- Risks/study notes: unlike SHA-512, only one optimized x86 implementation is visible here; no SSSE3/SSE fallback exists in this header, so unsupported CPUs stay on generic code.

## `sources/bpf-next/lib/ctype.c`
- Purpose: defines the kernel’s `_ctype[]` classification table used by `<linux/ctype.h>`.
- Important symbols: `_ctype` is a 256-byte table of bitmasks like `_C`, `_S`, `_SP`, `_P`, `_D`, `_U`, `_L`, `_X`; it is `EXPORT_SYMBOL`.
- Dependencies/configuration: includes `<linux/ctype.h>`, `<linux/compiler.h>`, and `<linux/export.h>`.
- Integration role: central data source for character classification helpers across kernel code; high-bit bytes are explicitly populated rather than inferred.
- Risks/study notes: behavior for bytes 128-255 is table-defined, not locale-driven; any change is ABI-like for every caller using ctype macros.

## `sources/bpf-next/lib/debug_info.c`
- Purpose: forces DWARF/debug type information for selected core structures to remain in builds with `CONFIG_DEBUG_INFO_REDUCED`.
- Important symbols: no functions or data; the file is intentionally only includes.
- Dependencies/configuration: pulls in a curated set of kernel and networking headers.
- Integration role: build artifact only; it exists so the final image contains debug metadata for common types even if no code here references them.
- Risks/study notes: the comment explicitly says not to add real code; maintenance is about include selection, not runtime behavior.

## `sources/bpf-next/lib/debug_locks.c`
- Purpose: global switchboard for kernel lock-debugging suppression after the first detected bug.
- Important symbols: `debug_locks`, `debug_locks_silent`, and `debug_locks_off()`.
- Dependencies/configuration: includes debug-lock, spinlock, mutex, rwsem, and export headers; `debug_locks_off()` relies on `__debug_locks_off()` and `console_verbose()`.
- Integration role: once a lock bug is detected elsewhere, this file centralizes “report first failure, then stop spamming” behavior; variables are GPL-exported for other debugging code.
- Risks/study notes: `debug_locks_off()` returning `1` is tied to console verbosity behavior when not silent; state is global and intentionally coarse-grained.

## `sources/bpf-next/lib/debugobjects.c`
- Purpose: generic lifetime/state-machine debugger for kernel objects, with tracking, fixups, pool management, debugfs stats, and optional selftest.
- Important symbols: hash table `obj_hash`, pools `pool_global`, `pool_to_free`, per-CPU `pool_pcpu`; core APIs `debug_object_init/activate/deactivate/destroy/free/assert_init/active_state`; alloc/free helpers; selftest descriptor and fixups under `CONFIG_DEBUG_OBJECTS_SELFTEST`.
- Dependencies/configuration: uses raw spinlocks, per-CPU state, workqueues, static keys, kmem caches, debugfs, CPU hotplug, early params (`debug_objects`, `no_debug_objects`), and multiple config guards (`DEBUG_OBJECTS_FREE`, `DEBUG_FS`, `HOTPLUG_CPU`, `PREEMPT_RT`).
- Integration role: hashed `struct debug_obj` records track object address, descriptor, primary state, and active substate; fast path uses per-CPU batch pools once `obj_cache_enabled` is on, with delayed work draining excess objects back to the slab cache.
- Risks/study notes: concurrency model is subtle: hash buckets are locked individually, pools mix per-CPU lockless assumptions with guarded batch movement, and OOM disables the subsystem globally; visible fixup hooks are the escape hatch for object-specific recovery logic.

## `sources/bpf-next/lib/dec_and_lock.c`
- Purpose: implements “decrement refcount and, if it hits zero, return with lock held” primitives.
- Important symbols: `atomic_dec_and_lock`, `_atomic_dec_and_lock_irqsave`, `atomic_dec_and_raw_lock`, `_atomic_dec_and_raw_lock_irqsave`.
- Dependencies/configuration: uses atomic APIs and both regular/raw spinlocks; all functions are exported.
- Integration role: the fast path uses `atomic_add_unless(atomic, -1, 1)` to avoid locking unless the counter was exactly 1; the slow path acquires the lock and performs the final `atomic_dec_and_test`.
- Risks/study notes: comments explicitly reject the naive `atomic_dec_and_test(); spin_lock();` sequence because the decrement-to-zero and lock acquisition must be serialized against concurrent ref takers or teardown paths.

## `sources/bpf-next/lib/decompress.c`
- Purpose: detects compression format from the first two bytes and returns the corresponding decompressor entry point.
- Important symbols: `struct compress_format`, `compressed_formats[]`, and `decompress_method()`.
- Dependencies/configuration: compile-time `CONFIG_DECOMPRESS_*` toggles map unavailable decompressors to `NULL`; includes all decompressor headers plus generic decompression API.
- Integration role: central format probe for preboot/initramfs-style callers; also optionally returns the human-readable format name.
- Risks/study notes: detection is strictly 2-byte magic based and returns a function pointer that may be `NULL` if support was compiled out; gzip has two accepted magics here.

## `sources/bpf-next/lib/decompress_bunzip2.c`
- Purpose: in-kernel bzip2 decompressor adapted from small-footprint userspace code.
- Important symbols: `struct bunzip_data`, Huffman `group_data`, status codes (`RETVAL_*`), and pipeline functions `get_bits`, `get_next_block`, `read_bunzip`, `start_bunzip`, `bunzip2`.
- Dependencies/configuration: uses `<linux/decompress/mm.h>` allocators and `CRC32_POLY_BE`; `STATIC/PREBOOT` changes whether it exposes `bunzip2()` or `__decompress()`.
- Integration role: parses bzip2 block headers, builds per-group Huffman tables, decodes MTF/run-length streams into `dbuf`, inverts Burrows-Wheeler, validates per-block and file CRCs, and supports either direct buffer output or callback flushing.
- Risks/study notes: this is stateful and streaming-capable but memory-heavy due to large intermediate buffers and selector tables; many integrity failures converge to generic negative return codes, so callers mostly get success/fail semantics.

## `sources/bpf-next/lib/decompress_inflate.c`
- Purpose: gzip/deflate wrapper around the kernel zlib inflate implementation.
- Important symbols: `__gunzip`, wrapper `gunzip` or `__decompress`, `nofill`, and the gzip header parsing/stream loop.
- Dependencies/configuration: in `STATIC` mode it directly includes zlib inflate source files (and optionally DFLTCC sources); linked mode includes zlib headers and `<linux/decompress/inflate.h>`.
- Integration role: validates gzip magic/method, skips the fixed header plus optional filename, initializes `z_stream`, repeatedly fills input and flushes output, and reports consumed input via `pos`.
- Risks/study notes: only a minimal subset of gzip header features is handled here; when `flush == NULL`, output size is treated as effectively unbounded unless caller supplies `out_len` in preboot mode.

## `sources/bpf-next/lib/decompress_unlz4.c`
- Purpose: LZ4 archive wrapper for compressed kernel/initramfs/initrd streams.
- Important symbols: `unlz4`, `ARCHIVE_MAGICNUMBER`, `LZ4_DEFAULT_UNCOMPRESSED_CHUNK_SIZE`, and preboot `__decompress`.
- Dependencies/configuration: in `STATIC` mode includes `lz4/lz4_decompress.c`; uses `<linux/lz4.h>`, preboot allocators, and unaligned little-endian reads.
- Integration role: validates the archive magic, reads per-chunk compressed sizes, decompresses each chunk with `LZ4_decompress_fast` in preboot or `LZ4_decompress_safe` otherwise, and supports either contiguous output or callback flushing.
- Risks/study notes: chunked format handling is wrapper-specific, not raw LZ4 frame format; preboot mode trusts a trailing uncompressed-size word (`input + in_len`) and subtracts 4 in its wrapper, which is easy to miss when auditing bounds.

## `sources/bpf-next/lib/decompress_unlzma.c`
- Purpose: small LZMA decompressor using an embedded range coder and probability model implementation.
- Important symbols: range coder `struct rc`, output `struct writer`, decoder state `struct cstate`, packed `struct lzma_header`, and core routines `rc_*`, `process_bit0`, `process_bit1`, `unlzma`.
- Dependencies/configuration: uses `<linux/decompress/mm.h>` allocators; `STATIC/PREBOOT` changes wrapper symbol exposure.
- Integration role: reads the LZMA properties/header, allocates the probability table based on `lc/lp`, drives literal and match/repetition decoding, and writes either to an in-memory dictionary/output buffer or through a flush callback.
- Risks/study notes: validity checks are mostly structural and bounds-based; dictionary wraparound semantics differ depending on whether flushing is active, so writer behavior is a key study point.

## `sources/bpf-next/lib/decompress_unlzo.c`
- Purpose: LZO/LZOP decompressor wrapper for kernel and initramfs use.
- Important symbols: `parse_header`, `unlzo`, `lzop_magic`, and size constants `LZO_BLOCK_SIZE`, `HEADER_SIZE_MIN/MAX`.
- Dependencies/configuration: `STATIC` includes `lzo/lzo1x_decompress_safe.c`; otherwise uses `<linux/decompress/unlzo.h>` and `<linux/lzo.h>`.
- Integration role: parses the lzop header, then iterates over block headers containing uncompressed/compressed sizes and checksums, handling uncompressed blocks with `memcpy()` and compressed blocks with `lzo1x_decompress_safe()`.
- Risks/study notes: header parsing is intentionally partial and only enough to skip metadata; streaming mode copies leftover unread bytes manually to avoid a `memmove()` dependency in preboot environments.

## `sources/bpf-next/lib/decompress_unxz.c`
- Purpose: XZ decompression wrapper with both single-call and streaming modes, plus substantial preboot support.
- Important symbols: `unxz`, preboot `__decompress`, `XZ_IOBUF_SIZE`, preboot-local `memeq`, `memzero`, `memmove`, and direct inclusion of decoder sources under `XZ_PREBOOT`.
- Dependencies/configuration: `STATIC` implies `XZ_PREBOOT`, internal CRC32, and architecture-specific BCJ filter selection; linked mode uses `<linux/xz.h>` APIs.
- Integration role: selects `xz_dec_init(XZ_SINGLE)` when both full input and full output are available, else `XZ_DYNALLOC`; manages fill/flush loops via `struct xz_buf`; tracks consumed input in `in_used`.
- Risks/study notes: the long top comment is operationally important because it documents in-place decompression safety assumptions; preboot mode replaces allocator and memory helpers, so behavior is partly architecture-boot-environment glue.

## `sources/bpf-next/lib/decompress_unzstd.c`
- Purpose: ZSTD decompression wrapper supporting single-buffer and streaming/callback use cases.
- Important symbols: `handle_zstd_error`, `decompress_single`, `__unzstd`, wrapper `unzstd` or `__decompress`, and constants `ZSTD_WINDOWSIZE_MAX`, `ZSTD_IOBUF_SIZE`.
- Dependencies/configuration: preboot mode includes `xxhash.c` and `zstd/decompress_sources.h`; runtime code uses `<linux/zstd.h>` and preboot allocators.
- Integration role: fast path uses `zstd_find_frame_compressed_size()` plus `zstd_decompress_dctx()` when whole buffers are present; streaming path reads the frame header to size the window/workspace, then drives `zstd_decompress_stream()` with optional flush callbacks.
- Risks/study notes: memory usage depends on advertised window size and can be large; error mapping intentionally collapses many zstd statuses into generic corruption messages.

## `sources/bpf-next/lib/devmem_is_allowed.c`
- Purpose: generic `/dev/mem` access policy helper.
- Important symbols: `devmem_is_allowed(unsigned long pfn)`.
- Dependencies/configuration: uses `iomem_is_exclusive()`, `PFN_PHYS()`, and `page_is_ram()`.
- Integration role: permits access only to non-RAM, non-exclusive physical pages; effectively blocks normal RAM and device-exclusive MMIO from `/dev/mem` read/write.
- Risks/study notes: behavior is intentionally stricter than “any mapped physical memory”; the comment states it mimics x86 policy.

## `sources/bpf-next/lib/devres.c`
- Purpose: managed-resource helpers for MMIO/IO-port mappings and cache/memtype reservations.
- Important symbols: `devm_ioremap*`, `devm_iounmap`, `devm_ioremap_resource*`, `devm_of_iomap`, `devm_ioport_map/unmap`, `devm_arch_phys_wc_add`, `devm_arch_io_reserve_memtype_wc`, plus internal release/match callbacks and `enum devm_ioremap_type`.
- Dependencies/configuration: depends on generic devres, IO mapping APIs, DT address translation, and optional `CONFIG_HAS_IOPORT_MAP`; uses `dev_err_probe()` and `IOMEM_ERR_PTR()` error-style returns.
- Integration role: wraps acquire/map/unmap lifetimes in device-managed storage so teardown happens automatically on detach; resource variants also request/release memory regions around ioremap.
- Risks/study notes: `devm_of_iomap()` is explicitly not a drop-in for `of_iomap()` because it enforces region ownership and can fail with `-EBUSY` on shared mappings; resource type and `IORESOURCE_MEM_NONPOSTED` flags affect mapping mode.

## `sources/bpf-next/lib/dhry.h`
- Purpose: shared declarations and type definitions for the in-kernel Dhrystone benchmark.
- Important symbols: benchmark types (`Enumeration`, `Rec_Type`, `Arr_*`), globals `Int_Glob` and `Ch_1_Glob`, procedure/function prototypes, and entry point `int dhry(int n)`.
- Dependencies/configuration: no external kernel headers here; this is a standalone benchmark interface/header.
- Integration role: defines the data model used across `dhry_1.c`, `dhry_2.c`, and the module runner.
- Risks/study notes: large comment block is part benchmark provenance and part measurement methodology; visible API expects callers to treat `dhry()` as “iterations in, performance or errno out”.

## `sources/bpf-next/lib/dhry_1.c`
- Purpose: main benchmark driver and half of the Dhrystone procedures.
- Important symbols: globals `Int_Glob`, `Ch_1_Glob`, static globals like `Ptr_Glob`, `Arr_1_Glob`, `Arr_2_Glob`; local procedures `Proc_1`..`Proc_5`; public `dhry(int n)`.
- Dependencies/configuration: uses `ktime_get()/ktime_ms_delta()` for timing, `kzalloc_obj`/`kfree` for benchmark records, and string helpers for setup and validation.
- Integration role: initializes the benchmark state, runs the Dhrystone loop `n` times, validates final state with debug/error logs, frees state, and returns Dhrystones/sec or `-EAGAIN` if runtime was under 2 seconds.
- Risks/study notes: this is benchmark code, not generic infrastructure; its output is partly self-checking, and the “at least 2 seconds” policy directly shapes caller retry logic.

## `sources/bpf-next/lib/dhry_2.c`
- Purpose: second half of the Dhrystone benchmark procedures and functions.
- Important symbols: `Func_3`, `Proc_6`, `Proc_7`, `Proc_8`, `Func_1`, `Func_2`.
- Dependencies/configuration: only includes `"dhry.h"` and `<linux/string.h>`.
- Integration role: supplies the small arithmetic/control-flow kernels called from `dhry()` in `dhry_1.c`; updates globals such as `Int_Glob` and `Ch_1_Glob` as part of the benchmark’s prescribed state transitions.
- Risks/study notes: code is intentionally branchy and repetitive to preserve benchmark distribution characteristics; comments document expected execution counts and values, which are useful when auditing correctness.

## `sources/bpf-next/lib/dhry_run.c`
- Purpose: loadable module frontend that triggers the Dhrystone benchmark via module parameters.
- Important symbols: module params `run` and `iterations`, `dhry_benchmark()`, custom param setter `dhry_run_set()`, and `module_init(dhry_init)`.
- Dependencies/configuration: uses kernel module APIs, SMP CPU pinning helpers (`get_cpu`/`put_cpu`), and `DHRY_VAX` for DMIPS scaling.
- Integration role: when `run` is set, it executes `dhry()`, auto-scales iteration count until runtime is long enough unless `iterations` is provided, and prints per-CPU Dhrystone/sec and DMIPS.
- Risks/study notes: the benchmark runs on the current CPU with preemption disabled via `get_cpu()`, so the result is per-CPU and intentionally local rather than system-wide.

## `sources/bpf-next/lib/digsig.c`
- Purpose: verifies RSA digital signatures against user key payloads, hashing data plus signature header with SHA-1.
- Important symbols: `pkcs_1_v1_5_decode_emsa`, `digsig_verify_rsa`, public `digsig_verify`.
- Dependencies/configuration: uses keyrings/user keys, MPI big-integer APIs, SHA-1, and `struct pubkey_hdr` / `struct signature_hdr` from `<linux/digsig.h>`.
- Integration role: finds a user key by hex keyid, parses RSA public key MPIs from the key payload, performs RSA public exponentiation on the signature, PKCS#1 v1.5-decodes the result, and compares it to the computed SHA-1 hash.
- Risks/study notes: visible implementation supports only RSA with SHA-1 and expects version/algo/layout-specific key payloads; error handling normalizes most failures to `-EINVAL`, which hides cause specificity from callers.

## `sources/bpf-next/lib/dim/Makefile`
- Purpose: Kbuild definition for the DIM library.
- Important symbols: `obj-$(CONFIG_DIMLIB) += dimlib.o` and composite object list `dimlib-y := dim.o net_dim.o rdma_dim.o`.
- Dependencies/configuration: build is gated by `CONFIG_DIMLIB`.
- Integration role: packages the common DIM core plus net and RDMA policy code into one library object.
- Risks/study notes: object composition shows `net_dim.c` and `rdma_dim.c` are policy layers atop shared helpers in `dim.c`.

## `sources/bpf-next/lib/dim/dim.c`
- Purpose: common DIM state-machine helpers and stat calculation.
- Important symbols: `dim_on_top`, `dim_turn`, `dim_park_on_top`, `dim_park_tired`, `dim_calc_stats`.
- Dependencies/configuration: depends on `<linux/dim.h>` types and macros like `BIT_GAP`, `DIM_NEVENTS`, and time helpers.
- Integration role: provides reusable movement/parking logic for profile tuning and computes normalized packet/byte/event/completion rates from two `dim_sample`s.
- Risks/study notes: `dim_calc_stats()` assumes 32-bit counter wrap handling via `BIT_GAP`; `delta_us == 0` makes stats invalid, so callers must tolerate skipped decisions.

## `sources/bpf-next/lib/dim/net_dim.c`
- Purpose: network-specific DIM policy, profile tables, and IRQ moderation plumbing.
- Important symbols: RX/TX moderation profile tables, `net_dim_get_*_moderation`, `net_dim_init_irq_moder`, `net_dim_free_irq_moder`, `net_dim_setting`, `net_dim`, and internal decision helpers.
- Dependencies/configuration: depends on `<linux/dim.h>`, `<linux/rtnetlink.h>`, RCU, workqueues, and a `struct net_device` field `irq_moder`.
- Integration role: owns the network profile search policy, dynamically chooses profile index based on traffic stats, schedules device-specific work when a new profile should be applied, and manages RCU-published moderation tables per device.
- Risks/study notes: decision logic compares bpms, then ppms, then event rate, so throughput dominates IRQ-rate reduction; lifetime rules matter because profiles are RCU-freed while readers fetch them locklessly.

## `sources/bpf-next/lib/dim/rdma_dim.c`
- Purpose: RDMA-specific DIM tuning policy.
- Important symbols: `rdma_dim_step`, `rdma_dim_stats_compare`, `rdma_dim_decision`, public `rdma_dim`.
- Dependencies/configuration: depends on `<linux/dim.h>` and shared DIM state/sample helpers.
- Integration role: updates a synthetic measuring sample from completion counts, computes stats when enough events accumulated, and moves the profile index based on completions/sec and completion/event ratio rather than packet/byte throughput.
- Risks/study notes: unlike net DIM, this code never uses parking/tired transitions aggressively in the visible logic; it can snap to profile 0 when stats are “same” but `cpe_ratio` is low relative to the current index.

## `sources/bpf-next/lib/dump_stack.c`
- Purpose: generic fallback implementation of `dump_stack()` and common task/stack metadata printing.
- Important symbols: `dump_stack_set_arch_desc`, `dump_stack_print_info`, `show_regs_print_info`, `dump_stack_lvl`, `dump_stack`, and `dump_stack_arch_desc_str`.
- Dependencies/configuration: uses scheduler/task metadata, taint reporting, utsname, build-id support, stop-machine/worker/scx debug printers, and printk CPU synchronization; optional formatting changes under `CONFIG_STACKTRACE_BUILD_ID`.
- Integration role: centralizes standard debug banner output before `show_stack()`, including CPU, UID, PID, taint, kernel release/version, preemption model, optional build ID, hardware name, and worker/stop/scx context.
- Risks/study notes: panic context is special-cased to avoid deadlock on printk CPU sync; arches can override `dump_stack()` but still reuse the shared info-printer helpers.
