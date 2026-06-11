## `sources/bpf-next/arch/powerpc/crypto/aesp10-ppc.pl`
Purpose: Perl perlasm generator for POWER8+/PowerISA 2.07 AES code, emitting key setup plus single-block encrypt/decrypt assembly with endian-aware output.

Important symbols/configuration: `$flavour` selects 32/64-bit ABI and LE/BE behavior; `${prefix}` is `aes_p10`; emits `.${prefix}_set_encrypt_key`, `.${prefix}_set_decrypt_key`, `.${prefix}_encrypt`, `.${prefix}_decrypt`. `Lconsts`/`rcon` build embedded round constants. The tail loop rewrites pseudo-ops marked with `?`, `le?`, `be?`, and endian-tagged data (`?rev`, `?inv`, `?asis`).

Dependencies: Requires sibling `ppc-xlate.pl`; assumes assemblers/consumers understand translated VMX/VSX/crypto opcodes; depends on PowerISA vcipher/vsbox instructions and VSX unaligned loads/stores.

Integration role: Source-generation step for the kernel’s PowerPC AES backend; produces ABI-specific assembly while hiding per-endian instruction shims in Perl rather than duplicating `.S` files.

Risks: Complex in-place endian rewriting is easy to break; uses `vrsave` SPR semantics that are later normalized by `ppc-xlate.pl`; alignment handling explicitly trades safety for speed near page boundaries; key schedule writes into partially aligned output using mask/select sequences, so layout assumptions matter.

Study notes: Read in three passes: ABI setup, key-schedule emitters (`Loop128`/`L192`/`L256`), then the final text post-processor that turns pseudo-assembly into concrete source.

## `sources/bpf-next/arch/powerpc/crypto/aesp8-ppc.h`
Purpose: Minimal declaration header for Power8 AES skcipher algorithm descriptors.

Important symbols/configuration: Externs `p8_aes_cbc_alg`, `p8_aes_ctr_alg`, `p8_aes_xts_alg`.

Dependencies: `linux/types.h`, `crypto/aes.h`, and the Linux crypto API type `struct skcipher_alg`.

Integration role: Shared interface between AES implementation units and the registration module in `vmx.c`.

Risks: No feature guards here; consumers must ensure the backing objects are linked only when VMX/vec crypto support is present.

Study notes: This file is purely linkage glue.

## `sources/bpf-next/arch/powerpc/crypto/ghashp10-ppc.pl`
Purpose: Perl generator for POWER8+/PowerISA 2.07 GHASH/GCM helper assembly.

Important symbols/configuration: Emits `.gcm_init_p10`, `.gcm_init_htable`, `.gcm_gmult_p10`, `.gcm_ghash_p10`. `$flavour` controls 32/64-bit ABI and LE/BE rewrite. `gcm_init_htable` precomputes H, H², H³, H⁴ table fragments using `vpmsumd`.

Dependencies: Uses `ppc-xlate.pl`; relies on vector polynomial multiply-sum instructions and VSX unaligned memory ops.

Integration role: Backend for GCM authentication on PowerPC crypto paths, separating table generation from multiply/hash fast paths.

Risks: Endian conversion is hidden behind `le?` rewrite markers, so reasoning directly from the template can be misleading. Table layout offsets (`0x10`, `0x20`, … `0xc0`) are ABI-relevant and must match C/assembly callers exactly.

Study notes: `gcm_init_p10` builds the minimal table; `gcm_init_htable` extends it for multi-power precomputation; `gmult` handles one Xi multiply; `ghash` streams 16-byte blocks.

## `sources/bpf-next/arch/powerpc/crypto/ppc-xlate.pl`
Purpose: Generic PowerPC perlasm “distiller” translating pseudo-assembly into assembler-flavor-specific source.

Important symbols/configuration: Closures for directives/opcodes like `$globl`, `$text`, `$size`, `$quad`, `$cmplw`, `$mtspr`, `$mfspr`; synthetic helpers for VSX and crypto instructions (`lvx_u`, `stvx_u`, `vcipher`, `vpmsumd`, etc.). `linux.*64le` enables `.abiversion 2` and suppresses real `vrsave` access.

Dependencies: Input is text from generator scripts; outputs to a named file. Uses regex-based parsing, not a full assembler grammar.

Integration role: Central portability layer letting one Perl source target Linux/AIX/OSX assemblers and old GNU as limitations.

Risks: Regex rewriting is brittle; opcode emission depends on exact mnemonic spelling and operand formatting; special-casing `vrsave` for `linux-ppc64le` silently converts SPR ops into no-ops/value `-1`, which matters for correctness reviews.

Study notes: Understand this before reading generated crypto Perl, because pseudo-mnemonics and directives are resolved here.

## `sources/bpf-next/arch/powerpc/crypto/vmx.c`
Purpose: Module init/exit wrapper registering Power8 AES VMX skcipher algorithms.

Important symbols/configuration: `p8_init()`, `p8_exit()`, `module_cpu_feature_match(PPC_MODULE_FEATURE_VEC_CRYPTO, p8_init)`.

Dependencies: Linux crypto registration APIs, CPU feature matching, and the three `p8_aes_*_alg` objects from `aesp8-ppc.h`.

Integration role: Runtime gating and lifecycle management for the Power8 vector-crypto AES module.

Risks: Registration order matters; unwind paths correctly mirror partial registration, but any future added algorithm must extend both init and exit paths consistently.

Study notes: This file does not implement crypto; it only publishes already-defined algorithms when hardware advertises vec-crypto.

## `sources/bpf-next/arch/powerpc/include/asm/8xx_immap.h`
Purpose: Register-map header for MPC8xx internal memory layout and related bitfield constants.

Important symbols/configuration: Large set of packed-ish C structs (`sysconf8xx_t`, `memctl8xx_t`, `sit8xx_t`, `cpm8xx_t`, `immap_t`, etc.) plus register bit macros like `BR_*`, `OR_*`, timer flags, `KAPWR_KEY`. Global `extern immap_t __iomem *mpc8xx_immr`.

Dependencies: Kernel-only, relies on PowerPC integer typedefs and MMIO conventions.

Integration role: Hardware ABI contract for low-level 8xx platform code accessing memory controller, CPM, FEC, timers, PCMCIA, I/O ports, and on-chip peripherals via C struct offsets.

Risks: Struct layout is the ABI here; padding arrays (`res*`) must match silicon manuals exactly. Type choices like `uint`, `ushort`, `u_char` are legacy and architecture-specific. Any accidental packing/alignment change would be catastrophic.

Study notes: Treat this as a memory-map schema, not generic code. The reserved fields are as important as named registers.

## `sources/bpf-next/arch/powerpc/include/asm/Kbuild`
Purpose: Kbuild metadata for generated and generic-exported PowerPC asm headers.

Important symbols/configuration: `generated-y += syscall_table_32.h`, `syscall_table_64.h`, `syscall_table_spu.h`; `generic-y += agp.h`, `mcs_spinlock.h`, `qrwlock.h`, `early_ioremap.h`.

Dependencies: Linux Kbuild include generation pipeline.

Integration role: Declares which headers are synthesized during build and which asm headers alias generic implementations.

Risks: Misdeclared generated headers break install/export phases rather than compilation units directly.

Study notes: Small but build-critical; affects header staging.

## `sources/bpf-next/arch/powerpc/include/asm/accounting.h`
Purpose: Declares per-CPU/accounting state used for PowerPC time accounting.

Important symbols/configuration: `struct cpu_accounting_data` with unscaled/scaled user/system times, IRQ/steal/idle accounting, and timebase snapshots.

Dependencies: `CONFIG_ARCH_HAS_SCALED_CPUTIME` toggles extra SPURR-based fields.

Integration role: Shared state container for scheduler/accounting code that samples TB/SPURR and accumulates cputime between ticks.

Risks: Layout changes affect per-CPU storage users; semantics depend on external code maintaining `starttime`/`startspurr` coherently.

Study notes: No behavior here, only a data contract.

## `sources/bpf-next/arch/powerpc/include/asm/archrandom.h`
Purpose: PowerPC arch RNG hook declarations.

Important symbols/configuration: `arch_get_random_longs()` inline stub always returns 0; `arch_get_random_seed_longs()` declared externally; optional `pnv_get_random_long()` under `CONFIG_PPC_POWERNV`.

Dependencies: Generic random subsystem consumes these architecture hooks.

Integration role: Advertises that plain architectural random-long generation is unavailable here by default, while seed generation may have platform-specific implementations.

Risks: The stub behavior means callers must fall back correctly; missing implementation of `arch_get_random_seed_longs()` elsewhere would surface at link time.

Study notes: This file intentionally leaves the fast path unimplemented.

## `sources/bpf-next/arch/powerpc/include/asm/asm-compat.h`
Purpose: Unifies inline-asm mnemonic strings and ABI constants across 32-bit and 64-bit PowerPC.

Important symbols/configuration: Macros like `PPC_LL`, `PPC_STL`, `PPC_LLARX`, `PPC_STLCX`, `PPC_LR_STKOFF`, `PPC_MIN_STKFRM`; big-endian adjusted load/store aliases (`LWZX_BE`, `LDX_BE`, etc.); `DS_FORM_CONSTRAINT` differs for Clang vs GCC.

Dependencies: `asm-const.h`, `asm/types.h`, `asm/ppc-opcode.h`, compiler config.

Integration role: Centralizes opcode spelling so headers like `atomic.h` and `bitops.h` can emit portable inline assembly.

Risks: Wrong mnemonic/constraint mapping breaks codegen subtly. The 32/64 split also defines stack frame ABI constants used by assembly glue.

Study notes: Read alongside inline-asm heavy headers to decode macro-expanded instructions.

## `sources/bpf-next/arch/powerpc/include/asm/asm-const.h`
Purpose: Minimal helpers for stringifying assembler constants from C or assembler contexts.

Important symbols/configuration: `stringify_in_c(...)`, `ASM_CONST(x)`; behavior differs under `__ASSEMBLER__`.

Dependencies: None beyond preprocessor context.

Integration role: Foundation macro layer used by many asm-related headers to share literals safely between C inline assembly and `.S` code.

Risks: Tiny but pervasive; bad stringification would cascade widely.

Study notes: Mostly infrastructure.

## `sources/bpf-next/arch/powerpc/include/asm/asm-offsets.h`
Purpose: Public wrapper for generated PowerPC asm offsets.

Important symbols/configuration: Sole include of `<generated/asm-offsets.h>`.

Dependencies: Build must generate that header.

Integration role: Stable include point for C/assembly consumers that need structure offsets/constants emitted by the build.

Risks: Pure include shim; failures reflect generation issues elsewhere.

Study notes: No local logic.

## `sources/bpf-next/arch/powerpc/include/asm/asm-prototypes.h`
Purpose: Declares C prototypes for exported or cross-language assembly symbols so modversioning and type checking can see them.

Important symbols/configuration: Ultravisor `ucall_norets`, OPAL `__opal_call`, runtime helpers (`__bswapdi2`, shifts, compares), tracing `_mcount`, TM helpers, KVM TM/guest entry helpers, DABR setters. Some functions become inline stubs when config disables support.

Dependencies: Many arch headers (`cacheflush`, `checksum`, `epapr_hcalls`, `dcr`, `mmu_context`, `ultravisor-api`) plus config guards.

Integration role: ABI bridge between assembly implementations and C callers/modules.

Risks: Prototype drift here vs assembly implementation causes silent ABI or modversion breakage. Variadic ultravisor entry is especially sensitive.

Study notes: Good map of exported low-level entry points.

## `sources/bpf-next/arch/powerpc/include/asm/asm.h`
Purpose: Very small assembly helper header.

Important symbols/configuration: Defines `_ASM_PTR` as `" .long "`.

Dependencies: None.

Integration role: Likely included by assembly sources that need a pointer-size directive abstraction, though this version only exposes `.long`.

Risks: Minimal, but surprising that it does not vary by 64-bit mode; likely used in a narrow context.

Study notes: Sparse file; usage context matters.

## `sources/bpf-next/arch/powerpc/include/asm/async_tx.h`
Purpose: PowerPC hook for async_tx channel selection, with 440SPe/SP special handling.

Important symbols/configuration: `ppc440spe_async_tx_find_best_channel()` under specific SoCs; otherwise `async_tx_find_channel(...)` maps to `__async_tx_find_channel()`.

Dependencies: DMA engine types and async_tx infrastructure from external includes.

Integration role: Lets arch code override generic channel selection for 440SPe/SP while preserving the generic API shape elsewhere.

Risks: Macro API substitution can hide call signatures; special-case platform path omits dependency argument `dep`.

Study notes: Mostly dispatch glue, not implementation.

## `sources/bpf-next/arch/powerpc/include/asm/atomic.h`
Purpose: Full implementation of PowerPC atomic and atomic64 primitives using reservation-based load/store conditional loops.

Important symbols/configuration: `arch_atomic_*`, `arch_atomic64_*`, macro generators `ATOMIC_OP*`; barrier helpers `__atomic_acquire_fence`/`__atomic_release_fence`; prefixed-instruction workarounds for `CONFIG_PPC_KERNEL_PREFIXED`; special helpers like `arch_atomic_fetch_add_unless`, `arch_atomic_dec_if_positive`, `arch_atomic64_inc_not_zero`.

Dependencies: `cmpxchg.h`, `barrier.h`, `asm-compat.h`; 64-bit half gated by `__powerpc64__`.

Integration role: Core architecture backend for Linux atomic APIs and lock-free counters.

Risks: Memory-ordering comments are important; relaxed ops rely on external acquire/release wrappers. Inline asm constraints differ for prefixed kernels and 64-bit DS-form loads/stores. There is a typo `#undef ATOPIC64_OPS` that appears harmless because the real macros are individually undefined after, but it is an indicator to review preprocessing carefully.

Study notes: Separate plain op, return-relaxed, and fetch-relaxed patterns; compare 32-bit `lwarx/stwcx.` vs 64-bit `ldarx/stdcx.` loops.

## `sources/bpf-next/arch/powerpc/include/asm/backlight.h`
Purpose: Kernel interface for PowerMac backlight control.

Important symbols/configuration: Globals `pmac_backlight`, `pmac_backlight_mutex`; control helpers like `pmac_backlight_key_*`, legacy brightness getters/setters, enable/disable calls.

Dependencies: Kernel-only; implementation lives in `platforms/powermac/backlight.c`.

Integration role: Declares cross-subsystem hooks for drivers/input/power management to manipulate PowerBook backlight state.

Risks: Global mutable device pointer plus global mutex makes ordering and lifetime external concerns.

Study notes: Interface-only header with inline convenience wrappers.

## `sources/bpf-next/arch/powerpc/include/asm/barrier.h`
Purpose: PowerPC memory barrier definitions for full, SMP, DMA, nospec, and persistent-memory ordering.

Important symbols/configuration: `__mb/__rmb/__wmb`, `__lwsync`, `__smp_*`, `data_barrier(x)`, `__smp_store_release`, `__smp_load_acquire`, `barrier_nospec()`, `pmem_wmb()`.

Dependencies: `ppc-opcode.h` for runtime-patchable barrier mnemonics; config selects `LWSYNC`, `mbar`, or `eieio` for `SMPWMB`.

Integration role: Fundamental ordering layer used by atomics, lock primitives, MM code, and speculation mitigations.

Risks: Commented semantics are subtle: `smp_mb()` still needs `sync`; `smp_wmb()` may map lighter. Runtime patching and Clang builtin conflicts are explicitly handled by `#undef __lwsync`.

Study notes: Distinguish “all memory” barriers from cacheable-memory-only SMP barriers.

## `sources/bpf-next/arch/powerpc/include/asm/bitops.h`
Purpose: Atomic and non-atomic bit operations plus bit-numbering helpers for PowerPC endianness conventions.

Important symbols/configuration: `PPC_BIT*` macros for IBM bit numbering, `DEFINE_BITOP`, `DEFINE_TESTOP`, `DEFINE_CLROP`, public APIs `arch_set_bit`, `arch_test_and_set_bit_lock`, `arch_xor_unlock_is_negative_byte`, `fls`, `fls64`, hweight declarations.

Dependencies: `asm-compat.h`, `synch.h`, `barrier.h`, and generic bitops headers.

Integration role: Architecture backend for Linux bitmaps, locks, scheduler bit operations, ext2 atomic setbit, and LE-oriented filesystem helpers.

Risks: Big-endian bit numbering differs from byte-oriented LE helpers; callers must use the right family. 32-bit optimization via `rlwinm` only applies for compile-time masks passing `is_rlwinm_mask_valid()`.

Study notes: The introductory comment is essential for understanding why bitmap numbering can look reversed on BE.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/kup.h`
Purpose: Book3S/32 KUAP support using segment-register key bits to gate kernel user access.

Important symbols/configuration: `KUAP_NONE`, `kuap_lock_one`, `kuap_unlock_one`, `uaccess_begin_32s`, `uaccess_end_32s`, save/restore helpers around `current->thread.kuap`, `allow_user_access`, `prevent_user_access`, `__bad_kuap_fault`.

Dependencies: Enabled only with `CONFIG_PPC_KUAP`; uses segment-register MMU (`mtsr/mfsr`, `mfsrin/mtsrin`), `current`, pt_regs, alignment-fixup helpers.

Integration role: Enforces write-side user access restrictions in the 32-bit hash-MMU model by toggling `SR_KS` on selected segments.

Risks: Only write access is tracked here; fault recovery manipulates `regs->kuap` and may emulate unaligned stores across segments. The state is thread-local and must stay synchronized with exception entry/exit paths.

Study notes: This is much more segment/MMU-specific than the 64-bit AMR-based KUAP path.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/mmu-hash.h`
Purpose: Definitions for 32-bit Book3S hash-MMU operation, including BAT encodings, segment-register bits, page table/hash structures, and user-segment update helpers.

Important symbols/configuration: BAT block size/protection macros; `BAT_PHYS_ADDR`/`PHYS_BAT_ADDR`; segment bits `SR_NX/SR_KP/SR_KS`; `struct hash_pte`; `mm_context_t`; `CTX_TO_VSID`; inline `update_user_segment(s)` and assembly macros for bulk segment writes.

Dependencies: Config-sensitive physical address width and MMU features; assembly side consumes generated offsets/macros.

Integration role: Core ABI/spec header for 32-bit hash translation, segment mapping, and BAT management.

Risks: VSID and BAT encoding must exactly match hardware hash functions. User segment update helpers depend on `TASK_SIZE` alignment and MMU feature checks.

Study notes: This file mixes architectural constants with both C and assembler helper paths.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/pgalloc.h`
Purpose: Page-table allocation/free helpers for Book3S/32.

Important symbols/configuration: `pgd_alloc/free`, `pmd_populate*`, `pgtable_free`, `pgtable_free_tlb`, `__tlb_remove_table`, `__pte_free_tlb`.

Dependencies: Slab caches `PGT_CACHE(...)`, `pte_fragment_free`, `tlb_remove_table`, and optionally `CONFIG_PPC_BOOK3S_603` for kernel half copy from `swapper_pg_dir`.

Integration role: MM backend wiring Linux page-table allocation onto PowerPC-specific table shapes and fragment logic.

Risks: Encodes shift in low bits of table pointer when queueing TLB frees; consumers must preserve that contract. 603 special-case copies kernel PGD entries on allocation.

Study notes: PMD level is mostly synthetic/no-real-PMD in this model.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/pgtable.h`
Purpose: Main 32-bit Book3S page-table format and operations for hash-MMU.

Important symbols/configuration: PTE software/hardware bits (`_PAGE_PRESENT`, `_PAGE_HASHPTE`, `_PAGE_READ`, etc.), swap encoding, `pte_update`, `flush_hash_entry`, accessors/modifiers, page-size layout constants, VMALLOC/IOREMAP address-space definitions.

Dependencies: `pgtable-masks.h`, hash flush/add routines, MMU feature checks, optional 64-bit PTE support on 32-bit platforms.

Integration role: Central implementation contract for mapping, updating, invalidating, and interpreting PTEs in the 32-bit hash page-table tree.

Risks: `pte_update` must synchronize with concurrent hash invalidation; `_PAGE_HASHPTE` preservation rules differ between UP/SMP and 32/64-bit PTEs. Address-space layout macros affect core VM placement.

Study notes: Key conceptual split is Linux page tables vs hardware hash table; many helpers exist just to keep them coherent.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/32/tlbflush.h`
Purpose: TLB flush API for 32-bit classic hash-MMU CPUs, abstracting hash-table-backed and no-hash cases.

Important symbols/configuration: `hash__flush_tlb_mm/page/range/gather`, `_tlbie`, `_tlbia`, inline `flush_tlb_*`, `local_flush_*`.

Dependencies: `mmu_has_feature(MMU_FTR_HPTE_TABLE)` decides whether to use hash-aware flushes or raw TLB invalidations.

Integration role: MM/TLB backend used by page-table update code and gather teardown.

Risks: Semantics differ materially between hash-table and 603/no-hash paths; `_tlbie` on UP includes `sync`, SMP version is external.

Study notes: Small wrapper layer around lower-level invalidation mechanisms.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash-4k.h`
Purpose: Hash-MMU page-table geometry and helpers for 64-bit systems using 4K base pages.

Important symbols/configuration: `H_*_INDEX_SIZE`, `MAX_EA_BITS_PER_CONTEXT`, `H_KERN_MAP_SIZE`, `H_KERN_VIRT_START`, `H_PAGE_*` flags, fragment sizing, pkey bit placement, `pte_set_hidx`, simple `real_pte_t` helpers, THP stubs that mostly `BUG()` or return unsupported.

Dependencies: Shared hash headers/types and `mmu_psize_defs`.

Integration role: Specializes the generic hash MMU layer for the simpler 4K PTE format with hash slot encoded directly in PTE bits.

Risks: Explicitly no transparent hugepage support in this configuration; remap_4k_pfn is just regular `remap_pfn_range`. Consumers must not assume 64K-style subpage metadata exists.

Study notes: Compare with `hash-64k.h` to see why 64K pages need an auxiliary hidx store.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash-64k.h`
Purpose: Hash-MMU page-table geometry and helpers for 64-bit systems using 64K base pages, including mixed 4K subpage handling.

Important symbols/configuration: `H_PAGE_COMBO`, `H_PAGE_4K_PFN`, `H_PAGE_HASHPTE`, hidx packing macros (`HIDX_*`), `__real_pte`, `pte_set_hidx`, `hash__remap_4k_pfn`, THP/hugetlb support helpers and slot-array accessors.

Dependencies: Shared hash MMU and page-size definitions; optional THP/HUGETLB configs.

Integration role: Extends generic hash MMU with a two-half PTE-page format storing both PTEs and per-subpage HPTE slot metadata, enabling 64K Linux pages backed by smaller HW pages.

Risks: Memory-ordering between hidx store and PTE store is explicit (`smp_wmb`/`smp_rmb`); any misuse corrupts hash slot tracking. Many helper invariants rely on 64K table layout and deposited side storage.

Study notes: This is one of the most format-specific headers in the set; subpage iteration macros are central.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash-pkey.h`
Purpose: Hash-MMU protection-key bit translation helpers.

Important symbols/configuration: `HASH_DEFAULT_KERNEL_KEY`; `hash__vmflag_to_pte_pkey_bits`, `pte_to_hpte_pkey_bits`, `hash__pte_to_pkey_bits`.

Dependencies: VM flag bits, hash PTE bit placement macros, MMU feature checks for KUAP/KUEP.

Integration role: Maps Linux VM/pte key representation into hash HPTE key bits, including default kernel-key substitution when KUAP/KUEP are active.

Risks: Kernel-key fallback is feature-sensitive; wrong translation would create silent access-control faults rather than obvious build failures.

Study notes: Small but security-relevant.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash.h`
Purpose: Generic 64-bit hash-MMU glue above page-size-specific formats.

Important symbols/configuration: Includes `hash-4k.h` or `hash-64k.h`; region layout macros (`H_VMALLOC_START`, `H_KERN_IO_START`, `H_VMEMMAP_START`), region IDs, `hash__pte_update`, `hash__ptep_set_access_flags`, `hash__set_pte_at`, hugepage flush hook declarations.

Dependencies: `slice.h`, MMU/page-size definitions, optional THP support.

Integration role: Unifies page-table operations, region decoding, and PTE update/flush behavior for all hash-translation 64-bit builds.

Risks: `hash__pte_update_one` uses `H_PAGE_BUSY` spinning semantics; callers must hold proper locks unless operating on huge mappings. Region ID logic is foundational for VSID/context selection.

Study notes: This is the central “policy” layer above `hash-4k`/`hash-64k`.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hugetlb.h`
Purpose: 64-bit Book3S hugetlb helpers bridging radix vs hash semantics and supported hugepage sizes.

Important symbols/configuration: `hstate_get_psize`, `gigantic_page_runtime_supported`, `check_and_get_huge_psize`, `flush_hugetlb_page`, `arch_has_huge_bootmem_alloc`, prot-commit prototypes.

Dependencies: Firmware feature detection, radix mode detection, `mmu_psize_defs`.

Integration role: Encodes which hugepage sizes are legal in each translation mode and exposes flush/update hooks for hugetlb operations.

Risks: Runtime support depends on LPAR/hash-vs-radix mode; wrong size validation would let unsupported hugepages enter page tables.

Study notes: The hash/radix split is explicit: radix supports 2M/1G, hash supports 16M/16G.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/kexec.h`
Purpose: Resets privileged state (AMR/IAMR/CIABR/DEXCR/HASHKEYR) before kexec on Book3S/64.

Important symbols/configuration: Inline `reset_sprs()` gated by CPU feature bits `CPU_FTR_ARCH_206`, `CPU_FTR_ARCH_207S`, `CPU_FTR_ARCH_31`, and `CPU_FTR_HVMODE`.

Dependencies: SPR accessors and `plpar_set_ciabr()` when not in hypervisor mode.

Integration role: Sanitizes execution environment so the next kernel does not inherit stale protection/debug state.

Risks: Feature gating is essential; writing unsupported SPRs would fault. `isync()` is used as final serialization before reset path.

Study notes: Security/state-hygiene oriented, not MM-specific.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/kup.h`
Purpose: KUAP/KUEP implementation for Book3S/64 using AMR/IAMR, with both assembly and C helpers.

Important symbols/configuration: AMR masks (`AMR_KUAP_BLOCK_READ/WRITE`, `AMR_KUEP_BLOCKED`), assembly macros for save/restore/lock, C helpers `kuap_user_restore`, `__kuap_kernel_restore`, `allow_user_access`, `prevent_user_access_return`, `restore_user_access`, `__bad_kuap_fault`.

Dependencies: `CONFIG_PPC_PKEY`, `CONFIG_PPC_KUAP`, `MMU_FTR_*` feature tests, `current->thread.regs`, static key `uaccess_flush_key`.

Integration role: Enforces kernel/user access protection on 64-bit systems and coordinates exception entry/exit, usercopy windows, and optional PKEY coexistence.

Risks: Correct CSI/isync placement is security-critical. Behavior differs when PKEY, KUAP, or KUEP features are absent; some helpers intentionally return blocked-state sentinels even when hardware support is missing.

Study notes: Assembly macros mirror the C helpers; both are needed to understand trap entry/return behavior.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/mmu-hash.h`
Purpose: Core architectural definitions for 64-bit hash-MMU, covering SLB, HPTE formats, VSID hashing, hash insertion interfaces, and per-mm hash context structures.

Important symbols/configuration: SLB/HPTE bitfields, `struct mmu_hash_ops`, `struct hash_pte`, `mmu_psize_defs` helpers, `hpte_encode_*`, `hpt_vpn`, `hpt_hash`, VSID scrambling constants, context range macros, `struct hash_mm_context`, `get_vsid`, `get_kernel_context`, `mk_esid_data`, `mk_vsid_data`.

Dependencies: Page definitions, slice/task-size headers, CPU/MMU feature checks.

Integration role: Architectural backbone for all 64-bit hash page-table and TLB code, including address-space segmentation and virtual-to-VSID derivation.

Risks: VSID/context math is fundamental and subtle; comments note avoidance of VSID 0 and context-space edges. `VA_BITS` and context sizing interact with hardware and GPU constraints.

Study notes: This is the most concept-dense MMU header here; understanding VSID generation and segment sizing is prerequisite for the hash codepath.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/mmu.h`
Purpose: Top-level 64-bit Book3S MMU configuration/state header, combining page-size definitions, hash/radix initialization hooks, and `mm_context_t`.

Important symbols/configuration: `struct mmu_psize_def`, `mmu_psize_defs[]`, process/partition table entry structs, `mm_context_t` with hash/radix-related state, helper accessors for hash slice context, `early_init_mmu*`, `setup_initial_memory_limit`, user-context/vsid helpers.

Dependencies: Includes `mmu-hash.h`; many feature/config branches for PKEY, SPAPR TCE, hash MMU, etc.

Integration role: Central MMU state definition consumed by architecture MM code, context allocation, early boot, and page-table allocators.

Risks: `mm_context_t` is hot-path shared state; layout changes ripple widely. Dual-mode hash/radix support means many helpers are meaningful only under certain configs.

Study notes: Think of this as the umbrella header tying hardware page sizes and Linux mm context together.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/pgalloc.h`
Purpose: 64-bit Book3S page-table allocation/free helpers for both radix and hash modes.

Important symbols/configuration: `radix__pgd_alloc/free`, generic `pgd_alloc/free`, `pud_alloc_one`, `pmd_alloc_one`, `pmd_populate*`, `pgtable_free_tlb`, `update_page_count`, `vmemmap_backing`.

Dependencies: Slab/page allocators, kmemleak, fragment allocators, mode checks via `radix_enabled()`.

Integration role: Implements architecture-specific table allocation policy, including radix large PGD allocation, hash slab caches, fragment-based PMD/PTE allocation, and kmemleak suppression for encoded table pointers.

Risks: Some tables may come from reserved early-boot pages and need special free paths. Cache-sharing/zeroing with hugetlb and 64K pages is explicitly called out.

Study notes: Many branches exist solely because page-table pointer encodings differ between radix and hash.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/pgtable-64k.h`
Purpose: Small 64K-page-specific helper overlay.

Important symbols/configuration: `remap_4k_pfn()` delegates to `hash__remap_4k_pfn()` and `BUG()`s if radix is enabled.

Dependencies: Hash-only mixed-page support.

Integration role: Exposes 4K remap on 64K base-page kernels where only hash mode supports it.

Risks: The unconditional `BUG()` under radix makes mode assumptions explicit; callers must gate appropriately.

Study notes: Tiny but clarifies a key capability asymmetry.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/pgtable.h`
Purpose: Main 64-bit Book3S page-table interface, abstracting over hash and radix modes while defining common PTE bits and hugepage/page-table operations.

Important symbols/configuration: Common `_PAGE_*` and `_RPAGE_*` bits, dynamic table geometry variables (`__pte_index_size`, etc.), address-space macros (`VMALLOC_START/END`, `KERN_IO_*`), hugepage helpers, swap encoding, accessors/modifiers for pte/pmd/pud/p4d, dispatchers to `hash__*` vs `radix__*`.

Dependencies: Includes both `hash.h` and `radix.h`, plus barrier/page-table-check infrastructure.

Integration role: Primary MM API surface for 64-bit PowerPC; nearly all higher-level memory-management code on this arch will flow through these helpers/macros.

Risks: Many helpers encode synchronization and transitional invalid states (`_PAGE_INVALID`, serializing PMDs during split). Dual-mode abstraction hides very different semantics underneath; reviewers must keep track of hash vs radix branches.

Study notes: Read common bits first, then focus on dispatch helpers (`pte_update`, `__set_pte_at`, hugepage ops) to see where mode-specific behavior diverges.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/pkeys.h`
Purpose: Thin public wrapper for Book3S/64 protection-key helpers.

Important symbols/configuration: `vmflag_to_pte_pkey_bits()`, `pte_to_pkey_bits()`; both refuse radix mode via `BUG()`.

Dependencies: `hash-pkey.h`, MMU feature detection.

Integration role: Public interface for memkey-related code to translate VM flags/PTEs on hash systems.

Risks: Radix unsupported here; callers must not invoke these in radix mode.

Study notes: Mostly policy wrapper around `hash-pkey.h`.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/radix-4k.h`
Purpose: Radix MMU page-table geometry for 4K-page kernels.

Important symbols/configuration: `RADIX_*_INDEX_SIZE`, `RADIX_PTE_FRAG_SIZE_SHIFT/NR`, `RADIX_PMD_FRAG_SIZE_SHIFT/NR`.

Dependencies: None beyond page-size constants.

Integration role: Supplies table sizing/fragmentation parameters used by the generic radix layer.

Risks: Geometry constants are effectively ABI for page-table walks.

Study notes: Pure configuration header.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/radix-64k.h`
Purpose: Radix MMU page-table geometry for 64K-page kernels.

Important symbols/configuration: `RADIX_*_INDEX_SIZE` with 256-byte PTE fragments; fragment count macros.

Dependencies: None beyond page-size constants.

Integration role: Counterpart to `radix-4k.h`, specializing radix table sizes for 64K base pages.

Risks: Same as above; wrong geometry breaks walk logic.

Study notes: Compare with 4K variant to see how radix keeps same upper levels but changes PTE fanout.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/radix.h`
Purpose: Radix MMU backend definitions and helpers for 64-bit Book3S.

Important symbols/configuration: Radix table val/bad bits, geometry, virtual layout macros, `radix__pte_update`, `radix__set_pte_at`, `radix__pmd_bad/pud_bad`, THP helpers, vmemmap creation/removal, kernel page mapping, radix tree size encoding.

Dependencies: Includes radix geometry headers, `cmpxchg.h`, TLB flush radix header, CPU feature detection.

Integration role: Provides the mode-specific implementation that `pgtable.h` dispatches to when radix is enabled.

Risks: Comments explicitly choose to avoid `ptesync` in `set_pte_at` for performance, tolerating spurious faults; that is subtle and architecture-dependent. Hugepage and vmemmap hooks are central to correctness.

Study notes: This is the radix counterpart to the hash headers; the update path is much simpler because there is no external hash table.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/slice.h`
Purpose: Slice management interface for 64-bit hash-MMU user address-space page-size selection and unmapped-area search.

Important symbols/configuration: Low/high slice geometry (`SLICE_LOW_SHIFT`, `SLICE_HIGH_SHIFT`, counts), `slice_get_unmapped_area`, `get_slice_psize`, `slice_set_range_psize`, `slice_init_new_context_exec`.

Dependencies: Only meaningful with `CONFIG_PPC_64S_HASH_MMU`; optionally advertises hugetlb/unmapped-area arch hooks.

Integration role: Lets the hash MMU choose per-region page sizes and placement, especially for mixed 4K/64K/huge mappings.

Risks: Slice bookkeeping errors would misprogram SLB/page-size assumptions for a process.

Study notes: Interface-only header; actual policy is elsewhere.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/tlbflush-hash.h`
Purpose: Hash-MMU TLB/hash flush batching and lazy MMU-mode helpers for 64-bit systems.

Important symbols/configuration: `PPC64_TLB_BATCH_NR`, `struct ppc64_tlb_batch`, per-CPU batch declaration, `arch_enter/flush/leave_lazy_mmu_mode`, flush APIs like `flush_hash_page`, `flush_hash_hugepage`, `hash__tlb_flush`.

Dependencies: Preemption control, per-CPU storage, radix mode checks.

Integration role: Provides batched deferred flush support for hash table invalidations and connects core mm gather flows to hash-specific flush machinery.

Risks: Lazy MMU mode disables preemption on hash path; callers must pair enter/leave correctly. Batch contents depend on `real_pte_t` interpretation from page-size-specific hash headers.

Study notes: Radix path exits early from these helpers, emphasizing how hash invalidation is more stateful.

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/tlbflush-radix.h`
Purpose: Radix MMU TLB/PWC flush API and page-size translation helpers.

Important symbols/configuration: `RIC_FLUSH_*`, `psize_to_rpti_pgsize`, `mmu_get_ap`, global/local radix flush prototypes, hugetlb and collapsed-PMD flush hooks.

Dependencies: Hypervisor call encodings (`hvcall.h`), `mmu_psize_defs`, optional `CONFIG_PPC_RADIX_MMU`.

Integration role: Central interface for radix-specific TLB invalidation at page, range, mm, LPID, and all-system scopes.

Risks: Unsupported builds provide `WARN_ON(1)` stubs, so accidental calls outside radix configs are obvious but fatal in practice. Page-size encoding mismatches would break invalidation precision.

Study notes: This file is mostly declarations plus small encoding helpers; implementation is elsewhere.
