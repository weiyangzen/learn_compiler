## `sources/bpf-next/arch/sparc/lib/GENcopy_from_user.S`
Purpose: thin wrapper that instantiates `GENmemcpy.S` as `GENcopy_from_user`, switching loads to user ASI (`ASI_AIUS`) and emitting fault entries via `EX_LD`. Important knobs are `FUNC_NAME`, `LOAD(type##a [addr] ASI_AIUS, ...)`, `EX_RETVAL(0)`, and `PREAMBLE`, which checks `%asi` and falls back to `raw_copy_in_user` when not in user-address-space mode. Integration is template-based with `GENmemcpy.S`; risk is that all fault semantics and tail-return counts depend on the included template and exception-table helpers.

## `sources/bpf-next/arch/sparc/lib/GENcopy_to_user.S`
Purpose: wrapper that turns `GENmemcpy.S` into `GENcopy_to_user`, replacing stores with user-ASl writes and exception-table entries via `EX_ST`. Key configuration is `STORE(type##a ... ASI_AIUS)`, `EX_RETVAL(0)`, and the `PREAMBLE` comment/logic that avoids expensive `%asi` writes and instead checks current `%asi` before possibly branching to `raw_copy_in_user`. Integration and risk profile mirror `GENcopy_from_user.S`: correctness is mostly in `GENmemcpy.S`, while this file defines user-fault behavior.

## `sources/bpf-next/arch/sparc/lib/GENmemcpy.S`
This is the generic sparc64 memcpy template used directly or specialized by macro overrides. Important symbols are the override macros (`EX_LD`, `EX_ST`, `LOAD`, `STORE`, `FUNC_NAME`, `PREAMBLE`, `EX_RETVAL`, `XCC`) plus helper return stubs like `GEN_retl_o4_1`; the main routine traps if `len` has bit 31 set, handles 8-byte aligned bulk copies, 4-byte small copies, and byte fallback. Dependencies are mostly macro-provided plus `linux/linkage.h` in-kernel; integration role is the base engine behind `GENcopy_*`. Risks: memcpy-only semantics (no overlap handling), hard-coded thresholds/alignment cases, and fault-return behavior being wrapper-dependent.

## `sources/bpf-next/arch/sparc/lib/GENpage.S`
Implements generic `GENcopy_user_page`, `GENclear_page`, and `GENclear_user_page` with straightforward 64-byte unrolled loops over `PAGE_SIZE`. It also embeds `generic_patch_pageops`, using `GEN_DO_PATCH` to rewrite `copy_user_page`, `_clear_page`, and `clear_user_page` into branches to these generic implementations; the patch logic depends on hand-built SPARC branch opcodes (`BRANCH_ALWAYS`, `NOP`) and `flush`. Risks are self-modifying-code fragility and dependence on correct branch displacement encoding.

## `sources/bpf-next/arch/sparc/lib/GENpatch.S`
Contains `generic_patch_copyops`, a runtime patcher that redirects `memcpy`, `raw_copy_from_user`, and `raw_copy_to_user` to the `GEN*` implementations. The only real logic is the shared `GEN_DO_PATCH` macro that writes a branch plus trailing `nop` into the old symbol entry and flushes the instruction cache line. Integration role is CPU-family fallback selection; risks are the usual patch-time correctness hazards and tight coupling to symbol entry layout.

## `sources/bpf-next/arch/sparc/lib/M7copy_from_user.S`
Wrapper that instantiates `M7memcpy.S` as `M7copy_from_user`, setting `LOAD(... %asi ...)`, `EX_LD`, `EX_LD_FP`, `EX_RETVAL(0)`, and an `%asi`-checking `PREAMBLE`. Compared with generic wrappers, this one also supports FP/VIS exception labels (`y##_fp`), which matters because `M7memcpy.S` has VIS-based unaligned paths. Integration is with `M7memcpy.S`; risk is that FP and ASI restoration are split across template/external helper code.

## `sources/bpf-next/arch/sparc/lib/M7copy_to_user.S`
This is the M7 store-side wrapper over `M7memcpy.S`, defining `STORE(... %asi)`, `STORE_ASI`, `STORE_MRU_ASI`, `EX_ST`, `EX_ST_FP`, and `EX_RETVAL(0)`. The visible configuration shows that M7 user copies can use block-init stores with distinct MRU/LRU ASIs while still checking `%asi` in `PREAMBLE` before falling back to `raw_copy_in_user`. Main study note: this file is mostly policy; the real behavior lives in `M7memcpy.S` plus Memcpy-utils fixup helpers.

## `sources/bpf-next/arch/sparc/lib/M7memcpy.S`
Core optimized M7/T7 memcpy template, with a long design comment that explains its size/alignment decision tree. Important configuration is the family of macro overrides, VIS/ASI dependencies (`visasm.h`, `asi.h`), thresholds like `SHORTCOPY=3`, `SMALL_MAX=128`, `MED_MAX/WMAX/UMAX=1024`, `ST_CHUNK=24`, and the block-init-store path using `STORE_INIT[_MRU]`; the function has small, medium, aligned-large, and unaligned-VIS branches, and user-copy variants rely on exception-target helpers such as `memcpy_retl_*`. Integration role is central: it backs `M7copy_from_user`, `M7copy_to_user`, and runtime patching. Risks are very high implementation complexity, VIS/FPU state requirements, hidden dependence on `Memcpy_utils.S`, and memcpy-only overlap semantics.

## `sources/bpf-next/arch/sparc/lib/M7memset.S`
Provides `M7memset`, `M7bzero`, `M7clear_page`, and `M7clear_user_page`, with a detailed algorithm comment describing byte/word/8-byte/block-init-store handling. Key configuration is `ASI_STBI_P`/`ASI_STBIMRU_P`, `ST_CHUNK=24`, `MIN_LOOP=16320`, `MIN_ZERO=512`; the code special-cases zero fills and large nonzero fills to amortize `membar` and `%asi` setup costs. Integration is via `M7patch.S`; risks are subtle `%asi` save/restore requirements, mixed code paths that fall through between entry points, and block-init-store ordering correctness.

## `sources/bpf-next/arch/sparc/lib/M7patch.S`
Defines three runtime patchers: `m7_patch_copyops`, `m7_patch_bzero`, and `m7_patch_pageops`, all using `NG_DO_PATCH` plus `ENTRY/ENDPROC`. Integration role is CPU-specific retargeting of generic/default symbols to M7 implementations, but the visible patch targets are mixed-family in places (`__clear_user -> NGclear_user`, `tsb_init -> NGtsb_init`, `copy_user_page -> NG4copy_user_page`), which is an important coupling note. Main risk is cross-generation symbol dependence and manual branch patching fragility.

## `sources/bpf-next/arch/sparc/lib/Makefile`
Build manifest for this library subtree. Important configuration is the split between `CONFIG_SPARC32` and `CONFIG_SPARC64`, plus inclusion of every variant family (`U1`, `U3`, `NG`, `NG2`, `NG4`, `M7`, `GEN`) and patch objects, with `Memcpy_utils.o` present only for sparc64. Integration role: it shows which templates are actually linked together and which helper objects must exist for exception/fixup labels.

## `sources/bpf-next/arch/sparc/lib/Memcpy_utils.S`
Utility object of exception-return helpers for memcpy/user-copy templates, especially the M7/NG4-style code that faults deep inside VIS or ASI paths. Important symbols are `__restore_asi_fp`, `__restore_asi`, and the large set of `memcpy_retl_*` stubs that adjust `%o0` based on bytes already copied before restoring `%asi` and optionally calling `VISExitHalf`. Dependencies are `linux/linkage.h`, `asm/asi.h`, and `asm/visasm.h`; main risk is name-based ABI coupling, since template assembly hardcodes these labels.

## `sources/bpf-next/arch/sparc/lib/NG2copy_from_user.S`
Niagara-2 user-load wrapper over `NG2memcpy.S`. It defines integer and FP exception-table macros, `LOAD(... %asi ...)`, `LOAD_BLK(... ASI_BLK_AIUS_4V ...)`, `EX_RETVAL(0)`, and the standard `%asi` `PREAMBLE` fallback to `raw_copy_in_user`. Study note: this wrapper exposes that NG2 has separate block-load ASI support beyond the plain load/store override used by generic code.

## `sources/bpf-next/arch/sparc/lib/NG2copy_to_user.S`
Niagara-2 user-store wrapper around `NG2memcpy.S`, enabling user ASI stores, user block-store ASI, and block-init-store ASI (`ASI_BLK_INIT_QUAD_LDD_AIUS`). Important macros are `STORE`, `STORE_ASI`, `STORE_BLK`, `EX_ST`, `EX_ST_FP`, and `PREAMBLE`; integration role is the store-side specialization of the NG2 memcpy engine. Risks again center on exception/fixup correctness and the split between wrapper policy and template behavior.

## `sources/bpf-next/arch/sparc/lib/NG2memcpy.S`
Large Niagara-2 memcpy template using VIS, block loads/stores, and cache-initializing stores. Important pieces are the many FPU helper macros (`FREG_FROB`, `FREG_LOAD_n`, `FREG_MOVE_n`), configurable `STORE_ASI`, inline restore helpers under `#ifndef EX_RETVAL`, and the multi-threshold flow: big block path for `len >= 4*64`, medium aligned/unaligned paths, and small fallbacks. Dependencies include `visasm.h`, `asi.h`, `linux/linkage.h`, and CPU-specific ASIs; integration role is backing `NG2copy_*` and runtime patching. Risks: very high branch/macro complexity, VIS restore correctness, and heavy dependence on precise alignment math.

## `sources/bpf-next/arch/sparc/lib/NG2patch.S`
Runtime patcher for Niagara-2 copy operations. It rewrites `memcpy`, `raw_copy_from_user`, and `raw_copy_to_user` to branch to `NG2memcpy`, `NG2copy_from_user`, and `NG2copy_to_user` respectively, using the shared handwritten branch-encoding macro. Integration is simple; risk is entirely in self-patching correctness.

## `sources/bpf-next/arch/sparc/lib/NG4clear_page.S`
Implements `NG4clear_page` and `NG4clear_user_page` using two `stxa` block-init MRU stores per 64-byte line across `PAGE_SIZE`. Dependencies are `asm/asi.h` and `asm/page.h`; integration role is the Niagara-4 page clear primitive used by runtime patching. Risk is mostly memory-ordering dependence on the final `membar #StoreLoad|#StoreStore`.

## `sources/bpf-next/arch/sparc/lib/NG4copy_from_user.S`
Minimal wrapper that instantiates `NG4memcpy.S` as `NG4copy_from_user`, using user-ASI loads plus integer/FP exception-table labels and `EX_RETVAL(0)`. The `PREAMBLE` matches the standard user-copy pattern by checking `%asi` and falling back to `raw_copy_in_user`. Integration and risks are those of `NG4memcpy.S`.

## `sources/bpf-next/arch/sparc/lib/NG4copy_page.S`
Niagara-4 page copy primitive, heavily unrolled over 64-byte chunks with strong read prefetches and block-init MRU stores (`ASI_ST_BLKINIT_MRU_P`). It depends on `PAGE_SIZE` and visible register scheduling rather than templates, and ends with `membar #StoreLoad | #StoreStore`. Integration role is the page-copy fast path selected by `NG4patch.S`; risk is tight coupling to cache-line size and assumed page granularity.

## `sources/bpf-next/arch/sparc/lib/NG4copy_to_user.S`
Store-side wrapper over `NG4memcpy.S`, configuring user ASI stores and `STORE_ASI=ASI_BLK_INIT_QUAD_LDD_AIUS` plus the standard exception-table and `%asi`-checking preamble. It exists purely to parameterize the shared NG4 memcpy engine for raw user copies. Main study note: compare with `M7copy_to_user.S` for similar wrapper strategy but fewer knobs.

## `sources/bpf-next/arch/sparc/lib/NG4fls.S`
Provides `NG4fls` and `__NG4fls` using a raw encoded `lzcnt` instruction (`.word 0x85b002e8`). `NG4fls` returns `64 - lzcnt(x)` and `__NG4fls` returns `63 - lzcnt(x)` after an explicit zero check, making this a patchable hardware-accelerated replacement for default `fls` helpers. Risk is architectural encoding dependence and silent breakage if the opcode or calling convention changes.

## `sources/bpf-next/arch/sparc/lib/NG4memcpy.S`
Niagara-4 memcpy template optimized around 128-byte thresholding, block-init stores, and a VIS fallback for large unaligned-source copies. Important symbols/configuration are `FPU_ENTER`, `NON_USER_COPY`, the override macros, and the large-path alignment logic that first aligns destination to 8 and then 64 bytes before using `STORE_INIT`; smaller paths handle 32-byte/8-byte/byte granularities. Dependencies include `visasm.h`, `asi.h`, `Memcpy_utils`-style exception labels, and wrapper-provided `PREAMBLE`. Risks are substantial: mixed VIS and non-VIS paths, exception fixups by name, and no overlap safety.

## `sources/bpf-next/arch/sparc/lib/NG4memset.S`
Implements `NG4memset` and `NG4bzero`, with `NG4memset` first building the repeated-byte pattern and then sharing the main body via fall-through into label `1`. The fast path uses `ASI_BLK_INIT_QUAD_LDD_P` for large aligned clears/fills, with a dedicated zero-fill loop and a different nonzero block-init loop; medium/tiny tails fall back to `stx/stw/stb`. Integration is via `NG4patch.S`; main risks are unusual shared-entry control flow and block-init-store ordering.

## `sources/bpf-next/arch/sparc/lib/NG4patch.S`
Runtime patcher for Niagara-4 copy ops, bzero/memset, page ops, and `fls`/`__fls`. Notable integration detail is that `niagara4_patch_bzero` points `__clear_user` and `tsb_init` at `NGclear_user`/`NGtsb_init`, so even the NG4 family reuses older Niagara symbols for some helpers. Risks are cross-family symbol coupling and handwritten instruction patching.

## `sources/bpf-next/arch/sparc/lib/NGbzero.S`
Niagara-family memset/bzero/clear_user implementation plus embedded `niagara_patch_bzero`. `NGmemset` constructs the repeated byte pattern then falls into `NGbzero`; `NGbzero` switches `%asi` between plain and block-init modes, handles alignment/tiny/medium/big cases, and `NGclear_user` chooses AIUS-specific ASIs when already in user mode. Dependencies are `asm/asi.h` and hidden fixup/return helper labels such as `__retl_o1_asi`; risk is that fault recovery and `%asi` restoration rely on nonlocal naming conventions.

## `sources/bpf-next/arch/sparc/lib/NGcopy_from_user.S`
Wrapper over `NGmemcpy.S` for Niagara user loads. Important overrides are `LOAD(... ASI_AIUS ...)`, `LOAD_TWIN(... ASI_BLK_INIT_QUAD_LDD_AIUS ...)`, `EX_RETVAL(%g0)`, and the `%asi` checking `PREAMBLE`. Integration note: unlike later VIS-based templates, this family uses integer/twin-load logic instead of FP exception-label pairs.

## `sources/bpf-next/arch/sparc/lib/NGcopy_to_user.S`
Store-side Niagara wrapper over `NGmemcpy.S`. It swaps in user ASI stores, `STORE_ASI=ASI_BLK_INIT_QUAD_LDD_AIUS`, `EX_RETVAL(%g0)`, and the normal `%asi` validation preamble before fallback to `raw_copy_in_user`. Risks are inherited from `NGmemcpy.S`, especially ASI restoration on faults.

## `sources/bpf-next/arch/sparc/lib/NGmemcpy.S`
Niagara memcpy template using register windows (`save/restore`), twin 16-byte block loads, and cache-initializing stores. Key pieces are `RESTORE_ASI`, `LOAD_TWIN`, inline exception return helpers under `#ifndef EX_RETVAL`, and the large block-copy path that aligns destination to 64 bytes and then chooses among 16-byte-aligned, 8-byte-aligned, or shift/mask cases before a byte tail. Dependencies include `asm/asi.h`, `asm/thread_info.h`, and wrapper macros; integration role is the base for `NGcopy_*` and runtime patching. Risks: complex alignment mixing, manual ASI management, and no overlap handling.

## `sources/bpf-next/arch/sparc/lib/NGpage.S`
Contains Niagara `NGcopy_user_page`, `NGclear_page`, `NGclear_user_page`, and `niagara_patch_pageops`. The page routines directly switch `%asi` to `ASI_BLK_INIT_QUAD_LDD_P`, use block loads/stores over `PAGE_SIZE`, and restore `%asi` plus `membar #Sync`; the bottom patch function rewires the generic symbols to these implementations. Study note: unlike UltraSPARC page ops, this file explicitly notes it avoids D-cache alias/FPU concerns.

## `sources/bpf-next/arch/sparc/lib/NGpatch.S`
Simple runtime patcher for Niagara copy routines. It redirects `memcpy` and raw user-copy entry points to `NGmemcpy`/`NGcopy_*` via branch rewriting. Risk and integration are identical to other `*patch.S` files.

## `sources/bpf-next/arch/sparc/lib/PeeCeeI.c`
Implements byte/word/long port-I/O helpers `outsb/outsw/outsl` and `insb/insw/insl`, all exported. Important behavior is the manual handling of unaligned buffers for 32-bit transfers: `outsl` and `insl` reconstruct aligned 32-bit values from odd-aligned byte streams with shifts and staged temporaries. Dependencies are `asm/io.h` and raw I/O primitives; risks are strict reliance on visible cast/alignment behavior and endianness-sensitive packing.

## `sources/bpf-next/arch/sparc/lib/U1copy_from_user.S`
UltraSPARC-I/II wrapper that instantiates `U1memcpy.S` as `raw_copy_from_user` using AIUS loads and block loads (`ASI_BLK_AIUS`). It defines both integer and FP exception tables, sets `EX_RETVAL(0)`, and performs the usual `%asi` check before falling back to `raw_copy_in_user`. Integration role is direct implementation of the raw symbol, not just a later patched alternative.

## `sources/bpf-next/arch/sparc/lib/U1copy_to_user.S`
Store-side UltraSPARC-I/II wrapper, instantiating `U1memcpy.S` as `raw_copy_to_user` with AIUS stores and block stores (`ASI_BLK_AIUS`). It has the same `%asi` validation preamble and exception wrapping strategy as the load-side file. Study note: this family is the baseline raw-copy implementation for older sparc64 CPUs.

## `sources/bpf-next/arch/sparc/lib/U1memcpy.S`
Very large UltraSPARC-I/II memcpy template with VIS-heavy large-copy logic and many exception-return helpers. Important macros/symbols are `FREG_FROB`, `MAIN_LOOP_CHUNK`, `STORE_SYNC`, `FINISH_VISCHUNK`, the numerous `U1_*` helper labels, and size splits at 16 bytes and `5 * 64`; large copies enter VIS mode, align destination to 64 bytes, and dispatch into one of eight alignment-specialized unrolled loops. Dependencies include `visasm.h`, `asi.h`, `linux/export.h`, and wrapper overrides; integration is as either `memcpy` or raw user-copy core. Risks are extreme complexity, reliance on VIS save/restore correctness, and fragile computed-jump layout.

## `sources/bpf-next/arch/sparc/lib/U3copy_from_user.S`
Wrapper that instantiates `U3memcpy.S` as `U3copy_from_user` with user-ASI loads and `EX_RETVAL(0)`. Visible asymmetry: unlike many other user-copy wrappers in this manifest, this file does not define a local `PREAMBLE`, so all pre-copy `%asi` handling is whatever `U3memcpy.S` itself provides when included. Study note: that difference is worth checking against callers if researching user ASI setup paths.

## `sources/bpf-next/arch/sparc/lib/U3copy_to_user.S`
Store-side wrapper over `U3memcpy.S` using AIUS stores/block stores and a visible `%asi` preamble that falls back to `raw_copy_in_user`. It also provides FP exception-table suffixing (`y##_fp`) for VIS paths and `EX_RETVAL(0)`. Integration is straightforward; risk is split policy between wrapper and template.

## `sources/bpf-next/arch/sparc/lib/U3memcpy.S`
UltraSPARC-III memcpy template, with large-copy VIS-half paths, prefetching, 64-byte block stores, and smaller aligned/unaligned integer tails. Important symbols include many `U3_retl_*` exception-return helpers, the three main thresholds (`len==0`, `<16`, `<192`), and the large-copy path that aligns destination to 64 bytes, then streams 64-byte blocks via faligndata into `STORE_BLK`. Dependencies are `visasm.h`, `asi.h`, wrapper overrides, and FP-state handling; integration is behind `U3copy_*` and `U3patch.S`. Risks: complex VIS/exception interplay, careful no-read-past-end logic, and wrapper asymmetry on `PREAMBLE`.

## `sources/bpf-next/arch/sparc/lib/U3patch.S`
Runtime patcher for UltraSPARC-III (“cheetah”) copy ops. It rewrites `memcpy` and raw user-copy entry points to branch to `U3memcpy`, `U3copy_from_user`, and `U3copy_to_user`. Risk is ordinary self-patching fragility.

## `sources/bpf-next/arch/sparc/lib/VISsave.S`
Implements `VISenter`, the low-level helper used by VIS entry macros to save FPU/VIS state into thread context. Important state is in `TI_FPDEPTH`, `TI_FPSAVED`, `TI_XFSR`, `TI_GSR`, and `TI_FPREGS`; the function handles nested FP users, conditionally saves lower/upper halves of the FPU register file, and claims preemption safety in the comment. Integration role is foundational for all VIS-based memcpy/page routines; risk is subtle per-thread save-depth logic and tight coupling to thread_info layout.

## `sources/bpf-next/arch/sparc/lib/ashldi3.S`
Implements `__ashldi3`, the libgcc-style 64-bit arithmetic left shift used by generated code. The routine splits behavior around shifts crossing 32 bits, building the high and low halves manually in `%o4/%o5` before returning. Integration is compiler runtime support; risk is only calling-convention correctness.

## `sources/bpf-next/arch/sparc/lib/ashrdi3.S`
Implements `__ashrdi3`, arithmetic right shift for 64-bit values on 32-bit SPARC calling conventions. It handles the cross-32-bit case separately, preserving sign extension in the high word. This is compiler support code with little external dependency beyond exported ABI.

## `sources/bpf-next/arch/sparc/lib/atomic32.c`
Lock-based 32-bit atomic implementation for sparc32. Important configuration is the small hashed spinlock table under `CONFIG_SMP`, macros generating `arch_atomic_fetch_*` and `arch_atomic_*_return`, plus explicit implementations of `xchg`, `cmpxchg`, `fetch_add_unless`, `sp32___{set,clear,change}_bit`, and sized `__cmpxchg_*`/`__xchg_u32`. Integration role is correctness fallback where lock-free atomics are unavailable; risks are contention on hashed locks and lack of true lock-free progress.

## `sources/bpf-next/arch/sparc/lib/atomic_64.S`
CAS/CASX-based atomic primitives for sparc64, with macro-generated add/sub/and/or/xor operations for 32-bit and 64-bit atomics plus return/fetch-return variants. Important dependencies are `asm/backoff.h` for retry backoff and CAS loops using `cas`/`casx`; `arch_atomic64_dec_if_positive` is the one bespoke helper. Integration is architecture atomic ABI support; risk is retry-loop correctness and dependence on CAS semantics without extra visible barriers.

## `sources/bpf-next/arch/sparc/lib/bitext.c`
Implements a bitmap-backed range allocator with `bit_map_string_get`, `bit_map_clear`, and `bit_map_init`. Key behavior is the rotating/colored search strategy (`num_colors`, `last_off`, `first_free`, `last_size`) under a spinlock, plus strict validation through `BUG()` when alignment/size invariants are violated. Risks are linear scans while holding the lock and intentionally fatal error handling on misuse.

## `sources/bpf-next/arch/sparc/lib/bitops.S`
sparc64 atomic bit operations implemented with `casx` loops and backoff. Important exported symbols are `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`, `set_bit`, `clear_bit`, and `change_bit`; bit selection is done by `nr >> 6` and `1 << (nr & 63)`. Integration is low-level bitmap/locking support; risk is entirely in CAS retry correctness and address computation.

## `sources/bpf-next/arch/sparc/lib/blockops.S`
Provides page-sized block zero/copy helpers `bzero_1page` and `__copy_1page`. Important macros are `BLAST_BLOCK` and `MIRROR_BLOCK`, both unrolled for cache-friendly 64-byte/32-byte subchunks and intended for common `PAGE_SIZE`/`2*PAGE_SIZE` memset cases noted in the comment. Risks: assumes alignment and fixed page-centric sizes.

## `sources/bpf-next/arch/sparc/lib/bzero.S`
Generic `memset`, `__bzero`, and `__clear_user` implementations for sparc64. `memset` constructs an 8-byte repeated pattern then falls into the `__bzero` body; the shared body uses byte/word/dword alignment, prefetch-assisted 64-byte stores, and `__clear_user` wraps the same algorithm with AIUS stores and exception fixups via `EX_ST`. Risks are fall-through control flow and dependence on hidden helper labels like `__retl_o1`.

## `sources/bpf-next/arch/sparc/lib/checksum_32.S`
32-bit SPARC checksum engine implementing `csum_partial` and `__csum_partial_copy_sparc_generic`. Important macros (`CSUM_BIGCHUNK`, `CSUMCOPY_BIGCHUNK[_ALIGNED]`, `EX`) drive heavily unrolled loops plus separate alignment/end-cruft handlers and fault recovery via `cc_fault`; the copy-and-checksum path has both aligned and slow bytewise fallback implementations. Integration role is networking checksum/copy hot path; risks are large fixup-table complexity and strict sensitivity to instruction ordering noted in comments.

## `sources/bpf-next/arch/sparc/lib/checksum_64.S`
64-bit SPARC `csum_partial` implementation. It handles odd-byte and halfword alignment separately, accumulates 32-bit words into a 64-bit sum to avoid add-with-carry overhead, then folds 64→32→16 bits and swaps bytes if the original address was odd (`%g7` flag). Integration is networking checksum support; main risk is subtle alignment-byte-order correctness.

## `sources/bpf-next/arch/sparc/lib/clear_page.S`
UltraSPARC `clear_page`/`clear_user_page` implementation using temporary DTLB mappings and VIS block stores. Important symbols are `clear_page_common`, `TLB_TAG_ACCESS`, `TI_PRE_COUNT`, `PAGE_KERNEL_LOCKED`, `TLBTEMP_BASE`, and the use of `VISEntryHalf` plus `ASI_BLK_P`; `clear_user_page` disables preemption, installs a temporary mapping, clears, then demaps. Integration role is the default high-performance page clear prior to CPU-family patching. Risks are MMU/TLB manipulation correctness and long dependency chain on thread_info/page-table constants.

## `sources/bpf-next/arch/sparc/lib/copy_in_user.S`
Implements `raw_copy_in_user`, copying from user pointer to user pointer with exception-table guarded AIUS loads/stores. The algorithm is intentionally simple: fast 8-byte/4-byte paths for small aligned copies and a byte fallback, with helper return stubs that compute remaining bytes. Integration note from the comment: this is used mostly for small compat-layer and register-window moves; risk is limited optimization and reliance on `%asi` already being set appropriately.

## `sources/bpf-next/arch/sparc/lib/copy_page.S`
UltraSPARC `copy_user_page` with temporary TLB mappings for both source and destination plus two possible copy implementations selected by patching `cheetah_copy_page_insn`. The visible code uses either a VIS-half streaming path or an ASI block-copy path, manipulates preemption count and DMMU state, and flushes/demaps both temporary mappings at the end. Integration role is the default copy-page primitive; risks are especially high because of mixed MMU, VIS, and runtime patch logic.

## `sources/bpf-next/arch/sparc/lib/copy_user.S`
Classic SPARC `__copy_user` implementation with dense exception/fixup machinery and explicit `__copy_user_begin`/`__copy_user_end` markers. Important macros are `EX`, `LD`, `ST`, and the various `MOVE_*CHUNK` helpers for aligned, halfword, and short copies; the function has optimized aligned paths and slower mismatch-alignment fallbacks. Integration role is the user-copy core for this ABI; risks are extensive fixup complexity and strong dependence on exact label layout.

## `sources/bpf-next/arch/sparc/lib/csum_copy.S`
Template for “copy while computing Internet checksum” functions. It parameterizes loads/stores/fault behavior through macros, keeps a rolling partial sum in `%o4`, tracks odd-address swapping via `GLOBAL_SPARE`, and provides both aligned 64-byte loops and unaligned slow fallback. Integration role is as a shared body for nocheck and user-copy checksum helpers; risk is that wrapper-defined exception behavior changes semantics significantly.

## `sources/bpf-next/arch/sparc/lib/csum_copy_from_user.S`
Wrapper that instantiates `csum_copy.S` as `csum_and_copy_from_user` with AIUS loads and a load-fault fixup that returns zero. Important configuration is `EX_LD` plus `LOAD(type##a [addr] %asi, ...)`. Integration is pure template specialization; risk is user-fault semantics being “return 0” from the fixup path.

## `sources/bpf-next/arch/sparc/lib/csum_copy_to_user.S`
Store-side wrapper over `csum_copy.S`, producing `csum_and_copy_to_user` with AIUS stores and a store-fault fixup returning zero. It only changes `EX_ST`, `FUNC_NAME`, and `STORE(...)`. Study note: from the prompt alone, both checksum user-copy wrappers signal faults identically via `%o0 = 0`.

## `sources/bpf-next/arch/sparc/lib/divdi3.S`
Software signed 64-bit divide routine `__divdi3`, derived from libgcc. It normalizes signs, handles several divisor-shape cases, uses shift/subtract restoring division, references `__clz_tab` for leading-zero assistance, and uses `%y` plus `mulscc` to refine quotient estimation. Integration is compiler-runtime support; risk is purely arithmetic/calling-convention subtlety.

## `sources/bpf-next/arch/sparc/lib/ffs.S`
Implements `ffs` and `__ffs`, with a pure-software bit-search path and an alternative patch section `.popc_6insn_patch` that can replace both with `popc`-based sequences. The software path progressively narrows 64→32→16→8→4→2→1 bits using conditional move-on-zero instructions. Integration role is generic bit-scan support; risk is patch-section coordination rather than core logic.

## `sources/bpf-next/arch/sparc/lib/fls.S`
Default `fls` implementation, explicitly documented as boot-time patchable on T4+. It checks progressively larger high-bit masks (`0xffff0000`, `0xff000000`, `0xf0000000`, `0xc0000000`) to compute the 1-based highest-set-bit position for 32-bit inputs. Integration is the baseline until `NG4fls`-style patching takes over.

## `sources/bpf-next/arch/sparc/lib/fls64.S`
Default `__fls` for 64-bit values. It repeatedly checks high halves/quarters/bytes/nibbles/bits by shifting the operand left and decrementing a position counter from 63 or 31 depending on whether the top 32 bits were nonzero. Integration is the boot-time-patchable baseline for 64-bit highest-set-bit search.

## `sources/bpf-next/arch/sparc/lib/hweight.S`
Exports `__arch_hweight8/16/32/64` as indirections to software helpers like `__sw_hweight32`, with optional replacement sequences in `.popc_3insn_patch`. Important integration detail is that the default ABI is a callable function, but the patch sections can turn them into direct `popc`-based implementations at boot/runtime. Risk is again patch orchestration, not the visible software stub.

## `sources/bpf-next/arch/sparc/lib/iomap.c`
Implements trivial sparc iomap interfaces. `ioport_map` returns the port number cast as an `__iomem` cookie, `ioport_unmap` is a no-op, and `pci_iounmap` is also a no-op under `CONFIG_PCI`. Integration is straightforward compatibility glue; risk is minimal because no real mapping state is maintained.

## `sources/bpf-next/arch/sparc/lib/ipcsum.S`
Defines `ip_fast_csum`, an IPv4 header checksum routine. It unrolls the first four header words, then loops over the remaining `ihl - 4` words, maintaining carries with `addccc/addc`, and finally folds to 16 bits plus ones-complements the result. Integration is a network hot path; risk is assuming correctly formatted header length/count inputs.

## `sources/bpf-next/arch/sparc/lib/libgcc.h`
Small support header for libgcc-style multiword arithmetic. It defines `word_type`, `DWstruct`, and `DWunion` for splitting/joining `long long` values, and includes `asm/byteorder.h`. Integration role is ABI/representation glue for libgcc helper code in this directory.

## `sources/bpf-next/arch/sparc/lib/locks.S`
Visible portion of low-level SMP read/write lock helpers: `___rw_read_enter`, `___rw_read_exit`, `___rw_read_try`, and `___rw_write_enter`, plus spin-on-write-lock loops. The implementation uses a lock byte at `[%g1 + 3]`, manipulates a counter word at `[%g1]`, and preserves `%o7` through `%g4`; comments explicitly optimize for fast-path cleverness. Risks are subtle state encoding in the shared word/byte and the fact that only part of the rwlock API is shown in this prompt.

## `sources/bpf-next/arch/sparc/lib/lshrdi3.S`
Implements logical right shift of a 64-bit value (`__lshrdi3`) for compiler-generated code. It distinguishes shifts crossing the 32-bit boundary and assembles result halves manually. Integration is pure runtime support.

## `sources/bpf-next/arch/sparc/lib/mcount.S`
Function tracing/profiling entry points `_mcount` and `mcount`, with conditional support for function tracer, dynamic ftrace, and function graph tracer. Important integration symbols are `ftrace_trace_function`, `ftrace_stub`, `ftrace_caller`, `ftrace_graph_caller`, `return_to_handler`, and `prepare_ftrace_return`; code saves the register window only when non-stub callbacks are active. Risks are ABI sensitivity and extensive compile-time feature branching.

## `sources/bpf-next/arch/sparc/lib/memcmp.S`
Straightforward optimized bytewise `memcmp`. It loads one byte from each buffer, subtracts, loops while equal and length remains, and returns the signed difference or zero. Integration is simple libc/kernel support; no unusual dependencies beyond `asm/asm.h`.

## `sources/bpf-next/arch/sparc/lib/memcpy.S`
Classic SPARC memcpy/memmove implementation for the 32-bit side. It contains both `memmove` overlap handling and `memcpy` fast paths, with macros for aligned/unaligned 128-byte chunks, short tails, and special reverse-byte copying when overlap requires backward movement. Integration role is the generic baseline; risks are dense control flow and separate unaligned-save-window path for harder cases.

## `sources/bpf-next/arch/sparc/lib/memmove.S`
Simple sparc64 `memmove` implementation separate from optimized memcpy templates. It handles overlap explicitly: backward byte copy when ranges overlap destructively, otherwise forward copy using 8-byte moves when pointers/length are jointly 8-byte aligned and byte moves otherwise; the comment notes why `memcpy` cannot always be reused because cache-initializing stores may clobber nearby source data. Integration is safety-first overlap support; risk is lower performance versus family-specific memcpy engines.

## `sources/bpf-next/arch/sparc/lib/memscan_32.S`
Implements optimized `__memscan_zero` and generic `memscan` for sparc32. `__memscan_zero` uses magic constants `LO_MAGIC` and `HI_MAGIC` to detect zero bytes wordwise, with careful alignment and byte-by-byte confirmation, while `memscan` itself is a simple byte loop for arbitrary target bytes. Integration role is search primitive support; risk is that only zero scanning gets the optimized word-at-a-time path.
