## `sources/bpf-next/arch/arm64/kvm/vgic/vgic.c`
Core ARM64 KVM VGIC runtime: IRQ lookup/refcounting for SPIs/LPIs/private IRQs, injection (`kvm_vgic_inject_irq()`), physical IRQ mapping, AP-list sorting/migration, LR packing, and guest entry/exit state sync (`kvm_vgic_sync_hwstate()`, `kvm_vgic_flush_hwstate()`). It depends on `vgic.h`, tracepoints, KVM core, xarray/RCU/refcounting, and v2/v3/v5 backend helpers; integration-wise it is the main control path between devices, guest-visible virtual interrupts, and hardware CPU interface state. Main risks are strict lock ordering/IRQ-disable requirements, LPI lifetime handling via deferred release, retry-heavy races when moving IRQs across VCPUs, and subtle LR overflow/nested virtualization behavior; study the AP-list lifecycle, `vgic_target_oracle()`, and the save/fold/prune/flush sequence first.

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic.h`
Primary VGIC interface/header: constants for affinity/sysreg/ITS encodings, helper predicates/macros, small inline state helpers, shared structs (`vgic_vmcr`, ITS structs, `ap_list_summary`), and the cross-file API surface for VGIC v2/v3/v4/v5, ITS, and nested support. It ties KVM VGIC C files to architecture register layouts and userspace ABI encodings; many inline helpers here directly shape behavior in `vgic.c` and backend files. Risk is that small-looking helpers encode architectural rules (pending semantics, LR counts, guest VTR filtering, direct IRQ support), so this header is worth reading as the semantic map before backend code.

## `sources/bpf-next/arch/arm64/kvm/vmid.c`
Implements KVM VMID allocation/generation rollover, closely modeled on the arm64 ASID allocator but with VMID-specific choices like immediate global context flush on rollover. Key symbols are `vmid_generation`, `vmid_map`, per-CPU `active_vmids`/`reserved_vmids`, `new_vmid()`, and `kvm_arm_vmid_update()`; it integrates with hyp TLB invalidation via `__kvm_flush_vm_context`. Main risks are rollover races, preserving reserved VMIDs across CPUs, and the assumption that there are more VMIDs than CPUs; study together with `arch/arm64/mm/context.c` since the algorithms intentionally mirror one another.

## `sources/bpf-next/arch/arm64/lib/Makefile`
Build manifest for arch/arm64 lib routines. It selects the core assembly/C helpers for memory/string/uaccess primitives and conditionally adds MTE, KASAN SW tags, and error injection support via config symbols such as `CONFIG_ARCH_HAS_UACCESS_FLUSHCACHE`, `CONFIG_ARM64_MTE`, and `CONFIG_KASAN_SW_TAGS`. Integration role is purely build wiring; study it to know which low-level routines are always present versus feature-gated.

## `sources/bpf-next/arch/arm64/lib/clear_page.S`
Page-sized zeroing primitive exported as `clear_page`, with fast MOPS path when `CONFIG_AS_HAS_MOPS` and CPU capability allow it, else DC ZVA-based clearing, else scalar 64-byte stores. Dependencies are page-size constants, alternative patching, and `dczid_el0`; it is used by higher-level page allocation/initialization paths. Risks are feature-dependent execution and assumptions about page alignment/size; useful to compare with `memset.S` and MTE zero/tag helpers.

## `sources/bpf-next/arch/arm64/lib/clear_user.S`
Implements `__arch_clear_user()` for fault-tolerant zeroing of user memory, returning bytes not cleared. It uses MOPS if available, otherwise size-tiered `sttr*` stores guarded by user-access exception fixups from `asm-uaccess.h`; integration is with generic uaccess clearing semantics. Key risk is subtle fixup math in labels `6f`-`9f`, which reconstruct the residual byte count after partial faults.

## `sources/bpf-next/arch/arm64/lib/copy_from_user.S`
Fault-tolerant user-to-kernel copy backend `__arch_copy_from_user()`. It defines load/store macro variants for the shared `copy_template.S`, uses user-faulting load primitives and final single-byte retry logic, and returns uncopied bytes. Dependencies are `asm-uaccess.h`, cache/alignment assumptions, and the template contract; study it jointly with `copy_to_user.S` and `copy_template.S` because behavior is largely template-driven.

## `sources/bpf-next/arch/arm64/lib/copy_page.S`
Optimized page copy primitive exported as `copy_page`, with MOPS fast path and otherwise a fully unrolled 128-byte streaming loop. It depends on page alignment and alternative patching; integration is page migration/copy logic such as `copy_highpage()`. Risk is mainly architectural feature dispatch; the non-MOPS path is intentionally register-heavy but straightforward.

## `sources/bpf-next/arch/arm64/lib/copy_template.S`
Shared copy engine included by both user-copy directions. It implements size classes, source alignment handling, optional MOPS copy via caller-provided `cpy1`, and a 64-byte pipelined bulk loop; the caller supplies faulting/non-faulting load/store macros. This file is the core algorithmic dependency behind `copy_from_user.S`/`copy_to_user.S`; study notes: its comments explain why copy order is chosen to keep `memmove`-style overlap safety properties.

## `sources/bpf-next/arch/arm64/lib/copy_to_user.S`
Kernel-to-user counterpart to `copy_from_user`, exporting `__arch_copy_to_user()`. It reuses `copy_template.S` with normal kernel loads and user-faulting stores, then applies fixup logic to compute the residual byte count after a store fault. Main risk is symmetry assumptions with the template plus the “try one byte harder” path before concluding nothing could be copied.

## `sources/bpf-next/arch/arm64/lib/csum.c`
C checksum helpers: `do_csum()` performs wide over-reading checksum accumulation with explicit `kasan_check_read()`, and `csum_ipv6_magic()` computes the IPv6 pseudo-header checksum. Important implementation details are 128-bit accumulation, endian-aware head/tail masking, and deliberate KASAN instrumentation suppression for performance/over-read tolerance. Risks are endian subtleties and reliance on “safe enough” over-read invariants; good study target for optimized but sanitizer-aware C.

## `sources/bpf-next/arch/arm64/lib/delay.c`
Busy-wait delay implementation built on the architectural virtual counter, with optional WFxT-assisted waiting and event-stream-assisted `wfe()` reduction before falling back to `cpu_relax()`. Key symbols are `__delay_cycles()`, `__delay()`, `__const_udelay()`, `__udelay()`, and `__ndelay()`. Integration is generic kernel timing; the notable design point is forcing `CNTVCT_EL0` to match KVM/WFxT expectations.

## `sources/bpf-next/arch/arm64/lib/error-inject.c`
Single helper `override_function_with_return()` for function error injection via kprobes. It rewrites the interrupted PC to the saved LR so the probed function returns immediately; integration is with Linux error-injection and kprobe infrastructure. Risk is low but semantics are architecture-specific register manipulation.

## `sources/bpf-next/arch/arm64/lib/insn.c`
Large instruction encode/decode library for AArch64/AArch32 helpers used by kprobes, patching, and low-level code generation. It covers immediate/register field extraction, branch/load/store/arithmetic/logical/system/barrier instruction synthesis, logical-immediate encoding, and branch-offset rewrites; dependencies are `asm/insn.h`, debug/kprobe headers, and Arm encoding rules. Biggest risks are silent architectural constraints embedded in validation paths and many `AARCH64_BREAK_FAULT` failure sentinels; study by grouping functions around one encoding family at a time.

## `sources/bpf-next/arch/arm64/lib/kasan_sw_tags.S`
Assembly thunk `__hwasan_tag_mismatch` bridging a compiler-generated non-AAPCS call into the normal `kasan_tag_mismatch` C ABI. It saves/restores a custom register frame from a pre-built 256-byte stack layout and preserves shadow-call-stack constraints conditionally. Integration is tag-based KASAN reporting; risk is entirely ABI/layout sensitivity.

## `sources/bpf-next/arch/arm64/lib/memchr.S`
Optimized `memchr` using 8-byte parallel byte-match detection (`REP8_01`/`REP8_7f`) plus byte cleanup. It depends on endian-aware bit scanning (`CPU_LE(rev)`) and unaligned accesses, and exports a weak `memchr`. Study note: it is a compact example of the classic “subtract/OR/test high bits” vector-within-a-register trick.

## `sources/bpf-next/arch/arm64/lib/memcmp.S`
Optimized `memcmp` with small-size fast paths, 16-byte aligned loop for larger inputs, and endian-aware return normalization to `-1/0/1`. It assumes unaligned accesses and uses last-block comparison to minimize branches. Risk points are boundary handling for short lengths and the distinction between raw byte difference and normalized tri-state result.

## `sources/bpf-next/arch/arm64/lib/memcpy.S`
Combined `memcpy`/`memmove` backend with overlap-safe forward/backward large-copy paths, small/medium size specializations, and optional MOPS replacement. Important symbols are `__pi_memcpy_generic`, `__pi_memcpy`, and aliases for `memcpy`/`memmove`; integration is foundational across the architecture. Study notes: the overlap check only exists for large copies, and the aliasing of memmove to memcpy is safe because the generic routine explicitly handles overlap.

## `sources/bpf-next/arch/arm64/lib/memset.S`
Optimized memset supporting small scalar tails, 16-byte aligned bulk stores, zero-specialized DC ZVA path, and optional MOPS. Dependencies include cache line size assumptions and `dczid_el0`; integration is generic memory fill and page initialization. Risks are around alignment/ZVA eligibility and the deliberate overwrite of some tail bytes to simplify control flow.

## `sources/bpf-next/arch/arm64/lib/mte.S`
ARMv8.5-MTE assembly helpers for tag maintenance: clear/copy/save/restore page tags, combined zero+tag clear, and ptrace-style tag transfer to/from user buffers. Key architectural dependencies are `LDGM/STGM`, `STZG/STZ2G`, `GMID_EL1`, and MTE granule/page constants. Integration role is core support for page allocation, migration, ptrace, and swap-like tag preservation; risk is strong dependence on exact MTE block-size semantics and user-fault fixups.

## `sources/bpf-next/arch/arm64/lib/strchr.S`
Simple byte-at-a-time `strchr` implementation, stopping on match or NUL and returning `NULL` if not found. It is intentionally minimal and exports a weak symbol. Study note: unlike the heavier string routines, this one prioritizes simplicity over word-at-a-time optimization.

## `sources/bpf-next/arch/arm64/lib/strcmp.S`
Optimized `strcmp` with aligned and misaligned paths, fast NUL detection, endian-specific handling, and MTE-safe assumptions. It compares 8-byte chunks using syndrome construction from “difference or NUL” bits and falls back carefully for misaligned inputs. Risk is the density of endian/misalignment control flow; reading comments around `L(misaligned8)` and `L(end)` is essential.

## `sources/bpf-next/arch/arm64/lib/strlen.S`
High-performance `strlen` using 16-byte early check, then 32-byte loop with fast ASCII-friendly NUL detection and fallback to accurate detection for non-ASCII bytes. It includes a page-crossing slow path and tight interaction with MTE/KASAN granule safety via `MIN_PAGE_SIZE`. Integration is standard libc-like infrastructure; main study point is how safety constraints shape the initial access strategy.

## `sources/bpf-next/arch/arm64/lib/strncmp.S`
Length-bounded version of `strcmp`, carrying all the same alignment/endian complexity plus limit tracking. Important implementation concepts are syndrome masking when the limit truncates a compared word and special handling for mutually aligned versus misaligned sources. Risk is highest in the misaligned word path where the code stitches bytes from two source loads under a moving length bound.

## `sources/bpf-next/arch/arm64/lib/strnlen.S`
Word-at-a-time bounded string length routine. It handles aligned and misaligned starts, computes word-count bounds without overflow, and returns `min(found_nul, limit)`. Dependencies are the standard NUL-detection bithacks; study note: this file is a good smaller companion to `strlen.S` because it keeps the same detection logic with simpler bulk flow.

## `sources/bpf-next/arch/arm64/lib/strrchr.S`
Straightforward byte-scan `strrchr` retaining the last seen match until hitting NUL. It exports a weak symbol and does not attempt word-at-a-time acceleration. Risk is negligible; useful mainly as a baseline/simple assembly example.

## `sources/bpf-next/arch/arm64/lib/tishift.S`
Implements compiler runtime 128-bit shift helpers `__ashlti3`, `__ashrti3`, and `__lshrti3` using two 64-bit halves. Integration role is supporting generated code needing `ti` shifts without libgcc. Risks are edge cases around shifts `>= 64`, which are handled in dedicated branches worth checking if debugging compiler-rt style issues.

## `sources/bpf-next/arch/arm64/lib/uaccess_flushcache.c`
Cache-maintaining user-copy helpers: `memcpy_flushcache()` copies then cleans to PoP, and `__copy_user_flushcache()` performs `raw_copy_from_user()` then cleans only the copied portion. Dependencies are generic memcpy/uaccess plus `dcache_clean_pop()`. Integration is for architectures/configurations requiring cache-visible persistence/ordering after copies; risk is the assumption that destination is cacheable memory.

## `sources/bpf-next/arch/arm64/mm/Makefile`
Build manifest for arm64 MM sources. It always includes core paging/fault/cache/flush/context pieces and conditionally adds contiguous-PTE, hugetlb, ptdump, MTE swap, GCS, and KASAN init units based on config. Study role is identifying feature entry points and sanitizer exceptions such as `KASAN_SANITIZE_* := n`.

## `sources/bpf-next/arch/arm64/mm/cache.S`
Assembly cache-maintenance primitives for I/D cache coherence at PoU/PoC/PoP, including user mappings and IDC/DIC/DCPOP capability patching. Key exports include `caches_clean_inval_pou`, `caches_clean_inval_user_pou`, `dcache_clean/inval_*`, and `icache_inval_pou`; dependencies are alternative patching and cache-line helper macros. Risk is architecture capability-dependent control flow and user-access fixup handling in the user PoU function.

## `sources/bpf-next/arch/arm64/mm/context.c`
ASID allocator and MM context-switch machinery for user/kernel address spaces. It manages generation rollover, reserved/pinned ASIDs, TLB flush deferral, TTBR programming (`cpu_do_switch_mm()`), KPTI pairing rules, and exposed pin/unpin helpers; this is the MM analogue to KVM’s VMID allocator. Major risks are concurrency/memory-ordering during rollover and the interaction among KPTI, pinned ASIDs, and CnP/PAN features; study `new_context()`, `check_and_switch_context()`, and `arm64_mm_context_get()/put()` together.

## `sources/bpf-next/arch/arm64/mm/contpte.c`
Implements contiguous-PTE fold/unfold and batched operations for user mappings. Important pieces are range alignment helpers, `contpte_convert()`, fold/unfold entry points, gathered lockless reads, multi-PTE set/clear/young/write-protect/access-flag helpers, and the long BBML2 no-abort correctness commentary. Integration is deep in arm64 page-table manipulation; risk is high because correctness depends on architectural contiguous-descriptor semantics, folio coverage invariants, and careful TLB flush elision rules.

## `sources/bpf-next/arch/arm64/mm/copypage.c`
High-page copy logic wrapping `copy_page()` with KASAN and MTE tag propagation. It handles normal pages and hugetlb folios differently, copying tags only when source tagging state requires it and resetting KASAN tags on destination. Integration is memory migration/COW/user-page copy paths; study note: the key value is the policy around when MTE tags are preserved versus initialized.

## `sources/bpf-next/arch/arm64/mm/dma-mapping.c`
Architecture DMA cache maintenance hooks: clean for device, invalidate for CPU on non-`DMA_TO_DEVICE`, prep coherent pages, and setup device DMA coherence/Xen ops. Dependencies are cacheflush helpers, device cache-line size, and Xen DMA setup. Risks are direct `phys_to_virt()` use and the warning when `ARCH_DMA_MINALIGN` undershoots hardware cache writeback granularity.

## `sources/bpf-next/arch/arm64/mm/extable.c`
Exception-table fixup handlers for uaccess copies, error-zero semantics, BPF, and unaligned zero-padded loads. Key functions are `insn_may_access_user()` and `fixup_exception()`, which consult exception-table metadata to decide if a kernel fault can be recovered. Integration role is central to making low-level assembly uaccess sequences recoverable; risk lies in matching ESR write/read direction against encoded extable metadata.

## `sources/bpf-next/arch/arm64/mm/fault.c`
Primary arm64 synchronous memory fault handler. It decodes ESR/FAR into `fault_info`, distinguishes EL0/EL1 faults, drives `handle_mm_fault()`, handles PAN/pKVM/MTE/GCS/PKU/KFENCE/APEI cases, sanitizes ESR for user delivery, and contains kernel-fault reporting helpers like `show_pte()` and `die_kernel_fault()`. This file integrates architecture exceptions with generic MM fault resolution; biggest risks are the many feature-specific special cases and the split between recoverable fixups, spurious translation faults, and fatal kernel aborts.

## `sources/bpf-next/arch/arm64/mm/fixmap.c`
Early and runtime fixmap management. It builds the boot-time fixmap page-table hierarchy from statically allocated tables, provides `__set_fixmap()` for mapping/unmapping fixed slots, and remaps the FDT via `fixmap_remap_fdt()`. Integration is early boot memory setup and special fixed virtual addresses; risk is mostly boot-order/page-table-level sensitivity.

## `sources/bpf-next/arch/arm64/mm/flush.c`
Higher-level cache/I-cache synchronization around executable user mappings, ptrace writes, and PMEM flushing. Important exports are `sync_icache_aliases()`, `copy_to_user_page()`, `__sync_icache_dcache()`, `flush_dcache_folio/page()`, and PMEM helpers. Integration role is bridging generic MM/page modifications to architecture cache maintenance; the main subtlety is tracking `PG_dcache_clean` per folio rather than eagerly flushing every change.

## `sources/bpf-next/arch/arm64/mm/gcs.c`
Guarded Control Stack support: allocation for clone/thread setup, `map_shadow_stack` syscall, EL0 mode programming, freeing, and prctl-style get/set/lock status operations. Dependencies are GCS sysregs/helpers, shadow-stack VM support, RLIMIT_STACK sizing, and user-copy helpers for cap tokens. Risks are feature gating, one-way enablement/locking semantics, and careful token placement/order requirements; study with the GCS-specific fault handling in `fault.c`.
