## `sources/bpf-next/arch/alpha/lib/stxncpy.S`
Internal Alpha assembly helper for bounded string copy used by `strncpy`, `stpncpy`, and `strncat`, with nonstandard calling/return conventions to share work across those APIs. Key symbols are `stxncpy_aligned` and `__stxncpy`; the code splits co-aligned vs unaligned source/destination paths, tracks end-of-count via `t10`, last byte written via `t12`, and uses Alpha byte-mask/extract ops (`mskq*`, `extq*`, `zap*`, `cmpbge`) to detect NUL and avoid over-reading. Integration role is low-level libc/kernel string primitive support on Alpha; main risks are alignment-sensitive control flow, SEGV avoidance in unaligned startup, and heavy ABI coupling to callers that expect the documented register side effects.

## `sources/bpf-next/arch/alpha/lib/stycpy.S`
Thin composition unit that assembles `strcpy`, `strcat`, and `stxcpy` implementations into one object, selecting `ev67-strcat.S` and `ev6-stxcpy.S` when configured. Dependencies are purely preprocessor/config driven (`CONFIG_ALPHA_EV67`, `CONFIG_ALPHA_EV6`). Study note: behavior lives in included assembly files, so this file’s role is build-time variant selection rather than standalone logic.

## `sources/bpf-next/arch/alpha/lib/styncpy.S`
Same pattern as `stycpy.S`, but for `strncpy`, `strncat`, and `stxncpy` variants. It selects EV67/EV6 optimized implementations through `CONFIG_ALPHA_EV67` and `CONFIG_ALPHA_EV6`. Risk is mostly build-time: object contents and symbol resolution change entirely via includes, so debugging requires following the selected include path.

## `sources/bpf-next/arch/alpha/lib/udelay.c`
Implements Alpha busy-wait delays using `rpcc` and a precomputed `loops_per_jiffy`; `__delay` spins on a signed 32-bit cycle delta, while `udelay`/`ndelay` scale microseconds/nanoseconds into loop counts using `HZ` and per-CPU `LPJ` on SMP. Dependencies include scheduler CPU lookup, `asm/param.h`, `asm/smp.h`, and exported kernel delay APIs. Risk: comments explicitly limit intended use to very short delays, and arithmetic/truncation depends on 32-bit cycle-counter behavior.

## `sources/bpf-next/arch/alpha/lib/udiv-qrnnd.S`
Assembly implementation of `__udiv_qrnnd`, exporting quotient and storing remainder through a pointer; it appears derived from GCC/GMP support code for 128/64-style division steps. It has separate paths for “large divisor” handling and uses repeated shift/subtract iterations over 16 loop chunks. Integration role is soft-fp / multiword arithmetic support; risks are hand-rolled arithmetic correctness and ABI dependency on exact argument register layout.

## `sources/bpf-next/arch/alpha/math-emu/Makefile`
Build file for Alpha FP emulation; suppresses warnings via `ccflags-y := -w`, builds `math-emu.o` when `CONFIG_MATHEMU=y`, and currently links only `math.o`. Integration is straightforward Kbuild aggregation. Risk: `-w` can hide useful diagnostics in fragile emulation code.

## `sources/bpf-next/arch/alpha/math-emu/math.c`
Core Alpha floating-point instruction emulator. `alpha_fp_emul()` fetches the trapped instruction with `get_user`, decodes opcode fields (`fa/fb/fc/func/src/mode`), uses soft-fp macros for S/D/Q operations and conversions, writes results back to FP registers immediately, and updates FP exception state in both software (`ieee_state`) and hardware (`fpcr`); `alpha_fp_emul_imprecise()` walks backward through the trap shadow to identify the triggering instruction for imprecise exceptions. Dependencies are Alpha FP register access helpers, `soft-fp`, thread IEEE state, and optional module hook replacement. Risks are decode completeness, fault handling on `get_user`, and subtle exception/NaN semantics; study this together with `sfp-util.h` and Alpha FP register helpers.

## `sources/bpf-next/arch/alpha/math-emu/sfp-util.h`
Alpha-specific glue for GNU soft-fp. It defines multiword arithmetic helpers, wires `udiv_qrnnd` to the assembly `__udiv_qrnnd`, forces normalization requirements, maps `abort()` to `goto bad_insn`, and hardcodes little-endian byte order for soft-fp. Integration role is making generic soft-fp macros compile against Alpha kernel conventions; risk is that `abort()` is nonstandard control flow and assumes callers provide a `bad_insn` label.

## `sources/bpf-next/arch/alpha/mm/Makefile`
Minimal Alpha MM build list: `init.o fault.o tlbflush.o`. It exists to register the architecture MM implementation with Kbuild. No logic beyond object selection.

## `sources/bpf-next/arch/alpha/mm/fault.c`
Alpha page-fault handler and MM context reload helper. `__load_new_mm_context()` allocates/reloads ASN/PTBR into the PCB; `do_page_fault()` handles prefetch-like loads into `$31`, distinguishes user/kernel/vmalloc faults, validates VMA permissions from `cause`, calls `handle_mm_fault`, and falls back to exception-table fixups or fatal kernel oops. Dependencies include Alpha MMU context/TLB helpers, perf software fault accounting, exception tables, and signal delivery. Risks are architecture-specific register mapping via `dpf_reg`, correct `cause` interpretation, and vmalloc synchronization path correctness.

## `sources/bpf-next/arch/alpha/mm/init.c`
Initializes Alpha page tables, VPTB self-map, console callback remapping, and zone limits. Important routines are `pgd_alloc`, `switch_to_system_map`, `callback_init`, `arch_zone_limits_init`, `paging_init`, and `srm_paging_stop`; the code explicitly preserves the original PCB to restore SRM console mappings later. Dependencies include HWRPB/CRB console metadata, boot-time page-table constructors, memblock, and Alpha console/TLB helpers. Risks center on early-boot address arithmetic and assumptions about console remap size/page-table depth.

## `sources/bpf-next/arch/alpha/mm/tlbflush.c`
Alpha-specific helper `migrate_flush_tlb_page()` for migration/compaction paths, combining mm-context/ASN handling with immediate per-page invalidation. UP path uses `flush_tlb_current`/`flush_tlb_other` plus `tbi`; SMP path synchronously runs `ipi_flush_mm_and_page()` on all CPUs and then opportunistically clears remote `mm->context[cpu]` when `mm_users <= 1`. Integration role is stronger-than-lazy shootdown semantics for migrated pages. Risks: this is recent-looking code with SMP coordination complexity, dependence on `asn_lock`, and possible sensitivity to stale `NR_CPUS` iteration.

## `sources/bpf-next/arch/arc/Kbuild`
Top-level ARC subdir aggregation: always builds `kernel/`, `mm/`, `net/`, and marks `boot/` as a clean-only subdir. This is pure build plumbing. Study note: all ARC source selection fans out from here plus `arch/arc/Makefile`.

## `sources/bpf-next/arch/arc/Kconfig`
Primary ARC architecture configuration matrix. It declares the `ARC` arch, selects broad generic kernel features, defines ISA/core choices, SMP, cache, MMU/page-size, DSP/FPU-adjacent options, memory layout knobs, debugging, and build-time DTB selection. Integration role is central feature gating for almost every ARC header/source in this subset; risk is option interdependence, especially ISA-vs-feature constraints and page-table/MMU combinations.

## `sources/bpf-next/arch/arc/Kconfig.debug`
Single debug option `16KSTACKS` that doubles kernel stack size from 8K to 16K. It directly affects `THREAD_SIZE_ORDER` in `thread_info.h` and all stack-layout-sensitive assembly. Risk is memory footprint and higher-order allocation pressure.

## `sources/bpf-next/arch/arc/Makefile`
ARC arch build flags and object layout. It chooses cross toolchain prefixes, derives `-mcpu` from ISA unless overridden by `CONFIG_ARC_TUNE_MCPU`, injects `current.h` and `-ffixed-gp` for `CONFIG_ARC_CURR_IN_REG`, configures ISA-specific codegen (`-mlock`, unaligned access, LL64, div/rem), unwind-table flags, disables small-data, sets endian flags, and defines boot image targets. Integration role is compiler/ABI policy; risk is high because these flags must match ABI/runtime assumptions in assembly and headers.

## `sources/bpf-next/arch/arc/boot/Makefile`
Builds bootable ARC images from `vmlinux`: raw binary, gzip/lzma compressed variants, and U-Boot `uImage.*`. It derives `UIMAGE_ENTRYADDR` by parsing ELF headers with `readelf`. Risk is toolchain/host dependency (`mkimage`, `readelf`) and build reproducibility if host tooling differs.

## `sources/bpf-next/arch/arc/boot/dts/Makefile`
Selects the built-in ARC DTB from `CONFIG_BUILTIN_DTB_NAME`, supports `CONFIG_OF_ALL_DTBS` wildcard enumeration, and adds board-specific DTC padding for `hsdk`. Integration is devicetree packaging. Risk is low; padding hint matters for image layout.

## `sources/bpf-next/arch/arc/include/asm/Kbuild`
Header export/build map for ARC asm headers. It adds `syscall_table_32.h` to generated syscall headers and forwards several headers to generic implementations. Integration role is UAPI/internal header composition.

## `sources/bpf-next/arch/arc/include/asm/arcregs.h`
Large catalog of ARC auxiliary register numbers, status/ECR bit definitions, and build-configuration register layouts. It also defines many bitfield structs (`bcr_*`) that decode hardware capability registers and helpers `is_isa_arcv2()` / `is_isa_arcompact()`. Dependencies include `soc/arc/arc_aux.h` and timers headers. Risks: endian-sensitive bitfields and one typo in the closing comment guard (`__ASEMBLY__`) suggest this file must be read carefully, especially when used from mixed C/asm code.

## `sources/bpf-next/arch/arc/include/asm/asm-offsets.h`
Thin wrapper around generated `asm-offsets.h`. It exists so assembly can include computed structure offsets. No standalone logic.

## `sources/bpf-next/arch/arc/include/asm/asserts.h`
Declares runtime config-vs-hardware validation helpers `chk_opt_strict` and `chk_opt_weak`, then wraps them in macros that pass `IS_ENABLED(opt)`. Integration role is boot-time sanity checking for optional hardware features like DSP/AGU. Risk is that mismatches escalate to panic/warn depending on macro used.

## `sources/bpf-next/arch/arc/include/asm/atomic-llsc.h`
LL/SC-backed 32-bit atomic operations for ARC. Macro families generate arithmetic/bitwise ops, `_return_relaxed`, and `fetch_*_relaxed` variants using `llock`/`scond` retry loops over `atomic_t->counter`. Dependencies are `CONFIG_ARC_HAS_LLSC` and the generic atomic API naming contract. Risk: all semantics are relaxed-only here, so ordering must come from generic wrappers/barriers.

## `sources/bpf-next/arch/arc/include/asm/atomic-spinlock.h`
Fallback atomic implementation when hardware LL/SC is unavailable. It serializes atomic ops with `atomic_ops_lock()`/`atomic_ops_unlock()` and updates the counter in C, relying on lock/unlock for full memory ordering. Integration role is UP and non-LLSC compatibility. Risk is performance and correctness dependence on the low-level IRQ/spinlock interop defined in `smp.h`.

## `sources/bpf-next/arch/arc/include/asm/atomic.h`
Top-level ARC atomic API selector. It provides `arch_atomic_read`, includes either `atomic-llsc.h` or `atomic-spinlock.h`, and chooses generic or ARCv2-specific 64-bit atomics. This header is the integration point that hides backend differences from the rest of the kernel.

## `sources/bpf-next/arch/arc/include/asm/atomic64-arcv2.h`
ARCv2-specific 64-bit atomics using `llockd`/`scondd`, plus 64-bit cmpxchg/xchg/dec-if-positive/fetch-add-unless. Important assumptions: `atomic64_t.counter` is `__aligned(8)` and slab alignment may be raised elsewhere to satisfy that. Dependencies include ARCv2 LL64+LLSC support and memory barriers from `barrier.h`. Risks: alignment is critical, ordering is partly provided by explicit `smp_mb()`, and inline asm uses paired low/high-word ops that are easy to misread.

## `sources/bpf-next/arch/arc/include/asm/barrier.h`
Defines ARC memory barriers. ARCv2 gets `dmb`-based `mb/rmb/wmb`; ARCompact gets only heavy `sync` as full `mb`, with generic fallbacks supplying SMP wrappers. Integration role is foundation for locking, atomics, MMIO, and context switch ordering. Study note: ARCv2 comments explicitly distinguish local vs SMP semantics.

## `sources/bpf-next/arch/arc/include/asm/bitops.h`
ARC bit-scan helpers with ISA-specific implementations. ARCompact defines `clz`, `fls`, `ffs`, `__fls`, `__ffs`; ARCv2 uses `fls.f`/`ffs.f` or builtins. It then includes generic hweight/lock/atomic/non-atomic helpers. Risk: one macro uses `FIELD_u6(word) FIELDC(word)` elsewhere in the disasm header, but this file itself looks consistent; main thing to study is differing zero-result semantics.

## `sources/bpf-next/arch/arc/include/asm/bug.h`
ARC bug/oops hooks. It declares register/stack dump helpers and defines `BUG()` as a warning plus `__builtin_trap()`, then enables generic bug infrastructure with `HAVE_ARCH_BUG`. Integration role is arch-specific diagnostics. Risk: `BUG()` is intentionally fatal and does not encode extra trap metadata.

## `sources/bpf-next/arch/arc/include/asm/cache.h`
Defines cache-line sizes, uncached address space, uncached access helpers, cache control register numbers, and I/O coherency register bits. Important config tie-ins are `CONFIG_ARC_CACHE_LINE_SHIFT`, `CONFIG_ARC_HAS_LL64`, and `CONFIG_ARC_HAS_LLSC` for `ARCH_SLAB_MINALIGN=8`. Integration role spans DMA alignment, cache maintenance code, and low-level MMIO-like uncached accesses. Risk: assumptions about uncached top-1G behavior and alignment-sensitive atomic64 embedding.

## `sources/bpf-next/arch/arc/include/asm/cacheflush.h`
ARC cache-flush API surface. Declares global/range/page flush helpers, DMA cache helpers, marks dcache folio flushing as arch-implemented, makes many VIVT-style hooks no-ops, and ensures `copy_to_user_page()` synchronizes I-cache for executable mappings. Integration role is VM, DMA, and breakpoint correctness. Risk: many operations are intentionally NOP depending on cache design, so callers must rely on the right abstraction.

## `sources/bpf-next/arch/arc/include/asm/cachetype.h`
Hardcodes cache aliasing properties: D-cache non-aliasing, I-cache aliasing. This feeds generic MM/cache code paths. Risk is purely architectural assumption mismatch.

## `sources/bpf-next/arch/arc/include/asm/checksum.h`
Optimized ARC networking checksums. `csum_fold` folds 32-bit partial sums; `ip_fast_csum` uses looped inline asm tuned for 4-byte IP headers; `csum_tcpudp_nofold` builds pseudo-header sums with endian-aware handling of `len`/`proto`. Dependencies include endian config and generic checksum APIs. Risk: inline asm scheduling/order is nontrivial, and comments note compiler alias-analysis regressions historically affected correctness.

## `sources/bpf-next/arch/arc/include/asm/cmpxchg.h`
Implements ARC `cmpxchg`/`xchg`, using LL/SC if available and spinlock/IRQ serialization otherwise. It special-cases 1-byte cmpxchg through `cmpxchg_emu_u8`, supports 4-byte native cmpxchg, and uses `ex` for exchange. Risks: the `__arch_xchg` macro appears to return `_val_` although the asm operand is named `val`, which is suspicious and worth verifying in the broader tree; correctness also depends on mixed use with non-LLSC code paths.

## `sources/bpf-next/arch/arc/include/asm/current.h`
Provides `current` as global register `gp` when `CONFIG_ARC_CURR_IN_REG` is enabled, otherwise falls back to asm-generic `current`. Integration role is performance-sensitive current-task access across C and assembly. Risk: compiler flags and every compilation unit must agree on the reserved `gp` convention.

## `sources/bpf-next/arch/arc/include/asm/delay.h`
ARC delay-loop primitives. `__delay` uses `lp_count` hardware loops; `__udelay` converts microseconds via 64-bit multiply against `HZ * loops_per_jiffy`, and `udelay(n)` rejects compile-time constants above 20000 via `__bad_udelay`. Integration role is small busy waits. Risk: correctness depends on `loops_per_jiffy` calibration and integer scaling assumptions.

## `sources/bpf-next/arch/arc/include/asm/disasm.h`
Instruction-decoding support for unaligned access emulation, kprobes, and kgdb. It defines opcode enums, flow classification, field extraction macros, `struct disasm_state`, and helper declarations to decode/register-read-register-write. Risk: `FIELD_u6(word)` references `FIELDC(word)`, which does not appear defined here and looks like a real typo; several sign-extension macros for long branches also merit careful checking.

## `sources/bpf-next/arch/arc/include/asm/dma.h`
Defines `MAX_DMA_ADDRESS` as `0xC0000000`. Integration role is DMA zone/address-limit policy and is used by memory init. Very small but ABI-significant for low-memory assumptions.

## `sources/bpf-next/arch/arc/include/asm/dsp-impl.h`
DSP save/restore and configuration glue for both asm and C. Assembly macros handle early DSP disable and IRQ-time save/restore of `DSP_CTRL`; C helpers implement context-switch AUX register swapping via `aex`, probe hardware presence via BCR reads, and validate Kconfig selections with `CHK_OPT_*`. Dependencies include `dsp.h`, `asserts.h`, `switch_to.h`, and many config options. Risks: save/restore coverage changes materially with `CONFIG_ARC_DSP_*`, so context-switch and interrupt behavior is config-sensitive.

## `sources/bpf-next/arch/arc/include/asm/dsp.h`
Defines `struct dsp_callee_regs`, the per-task saved DSP/AGU register set. Integration role is storage layout used by `dsp-impl.h` save/restore logic and by thread structures. Risk: field names must stay aligned with AUX register macro names for offset-based macros to work.

## `sources/bpf-next/arch/arc/include/asm/dwarf.h`
Abstracts CFI directives for ARC assembly. If `ARC_DW2_UNWIND_AS_CFI` is defined, macros expand to real `.cfi_*`; otherwise they become comment markers. Integration role is conditional unwind metadata generation without duplicating assembly sources. Risk is mainly tooling dependence on assembler support detection.

## `sources/bpf-next/arch/arc/include/asm/elf.h`
Kernel-side ARC ELF definitions: selects `EM_ARCOMPACT` vs `EM_ARCV2`, defines module relocation types, ELF class/data, `ELF_ET_DYN_BASE`, platform init, and arch check hook. Integration role spans exec, module loader, and coredump behavior. Risk: any mismatch with UAPI ELF flags or toolchain expectations breaks userspace/module compatibility.

## `sources/bpf-next/arch/arc/include/asm/entry-arcv2.h`
ARCv2 interrupt/exception entry/exit macros. It documents the `pt_regs` stack layout, defines `INTERRUPT_PROLOGUE`, `EXCEPTION_PROLOGUE*`, save/restore helpers for auto-saved and manually saved registers, DSP hooks, and current-task helpers. Integration role is critical ABI between hardware traps and C handlers. Risks are extreme: every offset/config option (`CONFIG_ARC_IRQ_NO_AUTOSAVE`, `CONFIG_ARC_HAS_ACCL_REGS`, DSP, `CURRENT_IN_REG`) changes saved state.

## `sources/bpf-next/arch/arc/include/asm/entry-compact.h`
ARCompact counterpart to the ARCv2 entry macros. It handles manual stack switching, register save/restore, nested interrupt corner cases (`CONFIG_ARC_COMPACT_IRQ_LEVELS`), fake returns from exceptions, and user/kernel stack capture. Integration role is the low-level trap ABI on ARC700-style cores. Risks are nested-interrupt stack correctness and reliance on scratch memory symbols such as `@ex_saved_reg1`.

## `sources/bpf-next/arch/arc/include/asm/entry.h`
Top-level entry abstraction. It selects `entry-compact.h` or `entry-arcv2.h`, wraps callee-saved user/kernel save/restore, provides task-stack/current-task assembly helpers, and declares C entry handlers like `do_page_fault`, `do_signal`, and misalignment traps. Integration role is the shared interface between arch assembly and C trap code. Study note: this is the central map of what low-level handlers must eventually call.

## `sources/bpf-next/arch/arc/include/asm/exec.h`
Defines `arch_align_stack()` as 16-byte alignment. Small but ABI-relevant for process startup and userspace calling conventions.

## `sources/bpf-next/arch/arc/include/asm/fpu.h`
ARC FPU context-switch header. Under `CONFIG_ARC_FPU_SAVE_RESTORE`, it defines saved-state structures differently for ARCompact vs ARCv2 and declares `fpu_init_task`/`fpu_save_restore`; otherwise those become no-ops. Integration role is task context persistence for optional FP hardware. Risk: layout and semantics differ materially by ISA.

## `sources/bpf-next/arch/arc/include/asm/futex.h`
Implements in-user futex atomic ops and cmpxchg using either LL/SC or plain load/store with preemption disabled. It uses exception tables for fault recovery, wraps operations with `smp_mb()`, validates user pointers with `access_ok`, and returns old values through `oval`/`uval`. Integration role is futex syscall backend. Risks are subtle ordering/fault paths and dependence on disabling preemption in non-LLSC mode to preserve atomicity.

## `sources/bpf-next/arch/arc/include/asm/highmem.h`
Defines ARC highmem fixmap/pkmap layout and helpers when `CONFIG_HIGHMEM` is enabled. It sets `FIXMAP_BASE`, `PKMAP_BASE`, address conversions, `arch_kmap_local_post_unmap`, and `flush_cache_kmaps()`. Integration role is temporary highmem mappings and TLB/cache maintenance. Risk: layout assumes one `PGDIR_SIZE` for fixmap/pkmap and interacts with `VMALLOC` sizing.

## `sources/bpf-next/arch/arc/include/asm/hugepage.h`
Hugetlb/THP helpers layered on PMD-as-PTE encoding. It defines `HPAGE_*`, PMD accessors/modifiers, `pmd_trans_huge`, PMD cache update/flush hooks, and `pmdp_establish`. Integration role is ARC hugepage support on top of generic MM. Risk: all semantics depend on `_PAGE_HW_SZ`; study alongside `pgtable-bits-arcv2.h` and `pgtable-levels.h`.

## `sources/bpf-next/arch/arc/include/asm/io.h`
ARC MMIO and port-I/O interface. It defines endian-aware raw read/write primitives, repeated access helpers that tolerate unaligned buffers, ordering wrappers with `__iormb/__iowmb`, and native vs fixed-endian relaxed/full APIs. Dependencies include ISA-dependent barriers and endian conversion helpers. Risks: correct device ordering depends on using the non-relaxed wrappers, and big-endian behavior is explicitly byte-swapped for device-register semantics.

## `sources/bpf-next/arch/arc/include/asm/irq.h`
Defines `NR_IRQS`, ARCv2-specific IPI/softirq/first-external IRQ numbers, and declares `arc_init_IRQ` / `arch_do_IRQ`. Integration role is the architecture IRQ namespace. Risk is platform/IDU sizing assumptions being baked into `NR_IRQS=512`.

## `sources/bpf-next/arch/arc/include/asm/irqflags-arcv2.h`
ARCv2 interrupt flag manipulation and IRQ-control register definitions. It provides `arch_local_irq_save/restore/enable/disable/save_flags`, disabled-state queries, softirq trigger/clear helpers, and assembly macros for trace-aware IRQ enable/disable. Integration role is foundational for locking and entry code. Risk: saved flags are encoded specially to match `clri/seti`, so callers must treat them as opaque.

## `sources/bpf-next/arch/arc/include/asm/irqflags-compact.h`
ARCompact IRQ flag control. It manipulates `status32` bits directly, optionally supports two interrupt levels, and exports C/asm save/restore/enable/disable helpers with memory clobbers. Integration role mirrors the ARCv2 version but with different hardware semantics. Risk: dual-level IRQ handling changes disabled-state logic and entry assumptions.

## `sources/bpf-next/arch/arc/include/asm/irqflags.h`
Simple ISA switch between `irqflags-compact.h` and `irqflags-arcv2.h`. It is the public include point for the rest of the arch/generic code.

## `sources/bpf-next/arch/arc/include/asm/jump_label.h`
ARC static key patching definitions. It fixes `JUMP_LABEL_NOP_SIZE=4`, emits aligned patch sites and `__jump_table` entries via `asm goto`, and defines 32-bit `jump_entry` fields. Integration role is arch support for jump labels/static branches. Risk: comments note current `.balign 4` is stricter than necessary and wastes NOP padding.

## `sources/bpf-next/arch/arc/include/asm/kdebug.h`
Defines small `enum die_val` values used by debug/fault paths. Minimal integration surface.

## `sources/bpf-next/arch/arc/include/asm/kgdb.h`
ARC kgdb ABI glue. It sets register counts, breakpoint instruction size/opcode mechanism (`trap_s 0x4`), and GDB register numbering for ARC registers. Dependencies include `ptrace.h` layouts and `CONFIG_KGDB`. Risk: register numbering is explicitly tied to GDB 7.5 and not older GDBs.

## `sources/bpf-next/arch/arc/include/asm/kprobes.h`
ARC kprobes definitions. It defines probe opcode types, trap instructions, max instruction/stack sizes, per-probe copied instruction state, and declares arch hooks including `trap_is_kprobe()`. Integration role is dynamic instrumentation. Risk: `flush_insn_slot` is a no-op here, so coherence must be guaranteed elsewhere.

## `sources/bpf-next/arch/arc/include/asm/linkage.h`
Assembly linkage helpers. It defines `ST2/LD2` dual-register save/load macros that collapse to `std/ldd` when LL64 exists, ICCM/DCCM section-placement macros, and `ENTRY_CFI`/`END_CFI` wrappers for symbol definitions with unwind metadata. Integration role is shared assembly ergonomics. Risk: these macros encode ABI assumptions about pair layout and section placement.

## `sources/bpf-next/arch/arc/include/asm/mach_desc.h`
Defines `struct machine_desc`, boot-time machine descriptor arrays, and `MACHINE_START`/`MACHINE_END` macros. Integration role is board/SoC-specific callback registration driven by DT compatibility matching. Study note: comments say only the first `dt_compat` entry is currently consulted.

## `sources/bpf-next/arch/arc/include/asm/mmu-arcv2.h`
MMUv3/MMUv4 register numbers, PID/TLB command constants, PTE bit masks used in PD0/PD1, and helpers to program ASID and cached PGD pointer. Integration role is the low-level MMU interface used by TLB/MM/context code. Risk: header name says “arcv2” but it covers MMUv3 too; PAE40 enablement and command differences are config-sensitive.

## `sources/bpf-next/arch/arc/include/asm/mmu.h`
Wraps `mm_context_t` as per-CPU ASID array and declares `do_tlb_overlap_fault`, then includes `mmu-arcv2.h`. It is the public MMU context type header. No algorithmic logic beyond type definition.

## `sources/bpf-next/arch/arc/include/asm/mmu_context.h`
Implements ARC ASID allocation and context switching. Key symbols are `MM_CTXT_*`, `asid_mm`, `asid_cpu`, `get_new_mmu_context`, `init_new_context`, `destroy_context`, and `switch_mm`; the design uses per-CPU 8-bit ASIDs plus generation bits to avoid global coordination. Dependencies include TLB flush helpers and `mmu_setup_*` functions. Risks are rollover handling, IRQ disabling around allocator state, and the intentionally aggregating `mm_cpumask` semantics.

## `sources/bpf-next/arch/arc/include/asm/module.h`
Adds ARC module-specific metadata storage in `struct mod_arch_specific`, mainly unwind table bookkeeping and `secstr`. Integration role is module loader support. Risk is only present when DWARF unwind is enabled.

## `sources/bpf-next/arch/arc/include/asm/page.h`
Core ARC page definitions and typed page-table wrappers. It handles PAE40 physical mask width, page-copy/clear helpers, defines `pgd_t/pud_t/pmd_t/pte_t/pgprot_t`, chooses `pfn_valid` policy depending on HIGHMEM, and maps `__pa/__va` as identity over ARC link/physical addresses. Integration role is fundamental MM ABI. Risks: comments warn that “virt” is really link/program address, and careless `virt_to_pfn` use can truncate in PAE40 builds.

## `sources/bpf-next/arch/arc/include/asm/pci.h`
ARC PCI arch constants for minimum I/O and memory windows and `pcibios_assign_all_busses()`. Small integration point for PCI core behavior.

## `sources/bpf-next/arch/arc/include/asm/perf_event.h`
Defines ARC performance-counter register numbers, bitfield layouts for build registers, ARC-specific perf event IDs, and `perf_arch_bpf_user_pt_regs`. Integration role is perf PMU support and eBPF perf register view. Risk: only declaration/constants here; actual PMU implementation must match these encodings.

## `sources/bpf-next/arch/arc/include/asm/pgalloc.h`
Page-table allocation/population helpers. It defines `pmd_populate_kernel`, `pmd_populate`, `pgd_alloc`, and higher-level populate/free helpers for 3/4-level paging, with comments about variable page-table sizes and PAE40 constraints. Integration role is MM page-table construction. Risk: pointer-width assumptions are explicit, especially the cast of PTE tables to `unsigned long`.

## `sources/bpf-next/arch/arc/include/asm/pgtable-bits-arcv2.h`
Defines ARC PTE flag bits, default user/kernel protections, PTE mutators/accessors, swap-entry encoding, and MMU-cache update hooks. Integration role is the software page-table format used by TLB management and generic MM. Risks: software-managed `_PAGE_ACCESSED/_PAGE_DIRTY`, swap encoding sharing `_PAGE_DIRTY` as exclusive marker, and the special COW rule that writable private mappings start without write permission.

## `sources/bpf-next/arch/arc/include/asm/pgtable-levels.h`
Defines virtual-address splits and page-table level folding for 2/3/4-level ARC paging. It computes `PGDIR_SHIFT`, optional `PUD_SHIFT`/`PMD_SHIFT`, pointer counts, and level access macros (`pgd/p4d/pud/pmd/pte_*`). Integration role is address-translation geometry used across MM. Risk: formulas vary with page size and hugepage config, so any consumer assuming fixed shifts is wrong.

## `sources/bpf-next/arch/arc/include/asm/pgtable.h`
Thin top-level ARC pgtable include tying together `pgtable-levels.h`, PTE bit definitions, `page.h`, and `mmu.h`, plus `USER_PTRS_PER_PGD` and `swapper_pg_dir` declaration. Integration role is the main include point for ARC page-table code.

## `sources/bpf-next/arch/arc/include/asm/processor.h`
Defines per-task `thread_struct`, `task_pt_regs`, kernel-stack register access helpers, `cpu_relax`, and the ARC virtual memory map constants (`TASK_SIZE`, `VMALLOC_START`, `VMALLOC_SIZE`, etc.). Integration role spans scheduler, unwinder, and MM layout. Risk: stack/register helpers depend on exact context-switch frame layout, and VMALLOC sizing couples to page-table geometry.

## `sources/bpf-next/arch/arc/include/asm/ptrace.h`
Kernel-side ptrace/register-state definitions. It defines `ecr_reg`, ISA-specific `struct pt_regs`, `struct callee_regs`, mode/query helpers (`user_mode`, `delay_mode`, syscall state), `current_pt_regs()`, register query/access functions, and syscall trace hooks. Integration role is the arch trap ABI surfaced to ptrace, signals, unwinding, and entry code. Risks: `pt_regs` layout differs significantly by ISA/config, so assembly offsets must stay synchronized.

## `sources/bpf-next/arch/arc/include/asm/sections.h`
Imports generic section markers and declares `__arc_dccm_base[]`. Small but relevant for DCCM placement/linker interactions.

## `sources/bpf-next/arch/arc/include/asm/serial.h`
Defines `BASE_BAUD` through `arc_early_base_baud()`, enabling early serial setup to derive baud from DT at runtime. Integration role is earlycon/8250 compatibility for multi-platform kernels.

## `sources/bpf-next/arch/arc/include/asm/setup.h`
Boot/setup declarations and helper macros for human-readable capability reporting. It exposes processor/memory/cache/MMU init entry points and utility macros like `IS_AVAIL*`. Integration role is early arch init and boot reporting. Risk is low; mostly interface definitions.

## `sources/bpf-next/arch/arc/include/asm/shmparam.h`
Defines `SHMLBA` as `2 * PAGE_SIZE` and forces SHMLBA enforcement. Integration role is SysV shared-memory alignment policy, likely reflecting cache-bin concerns.

## `sources/bpf-next/arch/arc/include/asm/smp.h`
ARC SMP API surface and fallback atomic-ops locking policy. Under `CONFIG_SMP` it declares IPI, secondary boot, and platform SMP callbacks; independently, it defines `atomic_ops_lock/unlock` for non-LLSC systems using IRQ disable and optionally a global spinlock. Integration role is both SMP bring-up and the hidden lock backend for atomic/cmpxchg fallbacks. Risk: cyclic-dependency workaround means low-level locking semantics are spread across headers.

## `sources/bpf-next/arch/arc/include/asm/spinlock.h`
Spinlock and rwlock implementations. With LL/SC it uses `llock/scond` retry loops plus explicit `smp_mb()` for acquire/release semantics; without LL/SC it falls back to `ex` or a mutexed `arch_rwlock_t`. Integration role is core locking. Risks: comments mention hardware quirks and unfair writer-starvable rwlocks; semantics differ materially between backends.

## `sources/bpf-next/arch/arc/include/asm/spinlock_types.h`
Defines `arch_spinlock_t` and `arch_rwlock_t` layouts and unlocked/locked constants. The rwlock uses a decrementing reader count from `0x01000000` and an optional embedded mutex for non-LLSC builds. Integration role is the shared lock ABI between C and asm.

## `sources/bpf-next/arch/arc/include/asm/stacktrace.h`
Declares `arc_unwind_core()` and documents its use for synchronous/asynchronous unwinding. Integration role is public stacktrace API. Study note: actual unwinding mechanics live elsewhere; this header is mainly contract/documentation.

## `sources/bpf-next/arch/arc/include/asm/string.h`
Declares ARC arch overrides for `memset`, `memcpy`, `memcmp`, `strchr`, `strcpy`, `strcmp`, and `strlen`, setting the corresponding `__HAVE_ARCH_*` macros. Integration role is optimized libc-like kernel primitives. Risk is ABI/performance only; implementations are outside this prompt.

## `sources/bpf-next/arch/arc/include/asm/switch_to.h`
Defines `switch_to(prev, next, last)` wrapper around `dsp_save_restore`, `fpu_save_restore`, and `__switch_to`, followed by `mb()`. Integration role is task context switching. Risk: ordering of auxiliary state save/restore relative to `__switch_to` is fixed here and must match assembly context-switch code.

## `sources/bpf-next/arch/arc/include/asm/syscall.h`
ARC syscall tracing/access helpers. It extracts syscall number from `r8` only when in user-mode trap state, rolls back `r0` to `orig_r0`, gets/sets return values and arguments, and reports audit arch IDs based on ISA/endian config. Integration role is ptrace/seccomp/audit compatibility. Study note: argument walking assumes the ARC syscall ABI packs six args downward from `r0`.

## `sources/bpf-next/arch/arc/include/asm/syscalls.h`
Declares ARC-specific syscall wrappers such as `sys_clone_wrapper`, `sys_cacheflush`, TLS syscalls, and `sys_arc_usr_cmpxchg`. Risk: the `sys_cacheflush` prototype appears malformed (`uint32_t, uint32_t uint32_t`) and likely would not compile as shown; that is the standout issue in this file.

## `sources/bpf-next/arch/arc/include/asm/thread_info.h`
Defines ARC `thread_info`, stack sizing, `current_thread_info()`, and TIF flag numbers/masks. Important config tie-in is `CONFIG_16KSTACKS`, which changes `THREAD_SIZE_ORDER`, and the structure contains `ksp`, `cpu`, TLS pointer, and task pointer. Integration role is entry, scheduling, and low-level return-to-user work flags. Risk: comments stress cacheline/assembly offset sensitivity.

## `sources/bpf-next/arch/arc/include/asm/timex.h`
Defines `CLOCK_TICK_RATE` and includes generic timex. It notes `get_cycles()` is unimplemented. Integration role is timekeeping constants; risk is that consumers expecting cycle counter support will not get arch-specific implementation here.

## `sources/bpf-next/arch/arc/include/asm/tlb.h`
Just includes generic TLB gather interfaces after `linux/pagemap.h`. It is the ARC include hook for generic MM TLB helpers.

## `sources/bpf-next/arch/arc/include/asm/tlbflush.h`
Declares local TLB flush helpers and maps global `flush_tlb_*` macros directly to local versions on UP, or to extern functions on SMP. It also exposes PMD-range flush when THP is enabled. Integration role is arch MM invalidation API. Risk: behavior splits sharply by SMP config.

## `sources/bpf-next/arch/arc/include/asm/uaccess.h`
Large ARC user-access implementation. It provides single-value `__get_user`/`__put_user` helpers with exception-table fixups, optimized `raw_copy_from_user`/`raw_copy_to_user` fast paths with constant-size laddering and aligned/unaligned fallbacks, and `__clear_user`. Dependencies include `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS`, exception tables, and generic uaccess wrappers. Risks are high: inline asm is complex, unaligned behavior is config-dependent, and any bug is security-critical.

## `sources/bpf-next/arch/arc/include/asm/unistd.h`
ARC syscall-number include and arch feature wants (`STAT64`, `CLONE`, `VFORK`, `FORK`), plus `NR_syscalls`. Small ABI header.

## `sources/bpf-next/arch/arc/include/asm/unwind.h`
ARC DWARF unwinding interface under `CONFIG_ARC_DW2_UNWIND`. It defines register snapshots, `unwind_frame_info`, stack-bound macros, unwind-table APIs, and no-op stubs when unwind is disabled. Integration role is backtracing/modules/unwind metadata. Risk: frame-pointer and non-frame-pointer modes diverge, and many helpers are stubbed to zero when disabled.

## `sources/bpf-next/arch/arc/include/asm/vermagic.h`
Hardcodes `MODULE_ARCH_VERMAGIC` to `"ARC700"`. Risk: that looks potentially too narrow for ARCv2 builds in this same tree subset, so module-version tagging should be cross-checked.

## `sources/bpf-next/arch/arc/include/asm/vmalloc.h`
Empty ARC vmalloc header guard. Integration role is just satisfying include structure; no visible logic.

## `sources/bpf-next/arch/arc/include/uapi/asm/Kbuild`
UAPI header export map: adds `unistd_32.h` and forwards `ucontext.h` to generic. Pure header packaging.

## `sources/bpf-next/arch/arc/include/uapi/asm/bpf_perf_event.h`
Defines `bpf_user_pt_regs_t` as `struct user_regs_struct`, pulling register ABI from `asm/ptrace.h`. Integration role is eBPF perf event/user-regs exposure.

## `sources/bpf-next/arch/arc/include/uapi/asm/byteorder.h`
Selects big- or little-endian UAPI byteorder helpers based on `__BIG_ENDIAN__`. Integration role is userspace-visible endianness ABI.

## `sources/bpf-next/arch/arc/include/uapi/asm/cachectl.h`
Userspace cacheflush ABI flags for ARC, including Android-oriented fine-grained constants and standard `ICACHE/DCACHE/BCACHE` aliases. Integration role is `cacheflush` syscall/userspace contract.

## `sources/bpf-next/arch/arc/include/uapi/asm/elf.h`
User-visible ARC ELF flags and register-set types. It defines `EF_ARC_OSABI_*`, picks current OSABI based on GCC version, and sizes general-register sets from `user_regs_struct`. Risk: GCC-version-based `EF_ARC_OSABI_CURRENT` is a notable toolchain ABI dependency.

## `sources/bpf-next/arch/arc/include/uapi/asm/page.h`
Userspace page constants. Kernel builds include `vdso/page.h`; userspace gets default `PAGE_SHIFT=13` / 8K page size unless other headers override it, plus `PAGE_OFFSET=0x80000000`. Integration role is ABI-visible memory layout. Risk: comments admit this default exists partly for noncompliant userspace code.

## `sources/bpf-next/arch/arc/include/uapi/asm/ptrace.h`
Userspace ptrace/signal register ABI. It defines `PTRACE_GET_THREAD_AREA`, `struct user_regs_struct` with scratch/callee split and ABI-preserving padding, plus `struct user_regs_arcv2` for extra ARCv2 registers. Integration role is ptrace, gdbserver, and signal-frame compatibility. Risk: comments stress padding is ABI-frozen even if no longer useful.

## `sources/bpf-next/arch/arc/include/uapi/asm/setup.h`
Intentional placeholder UAPI header so generation scripts keep emitting it. No code, but it is part of the exported header set.

## `sources/bpf-next/arch/arc/include/uapi/asm/sigcontext.h`
Defines user-visible `struct sigcontext` as `user_regs_struct` plus ARCv2 extension registers. Integration role is signal-frame ABI. Study note: this file is the stable userspace counterpart to the kernel-only `pt_regs` definitions.
