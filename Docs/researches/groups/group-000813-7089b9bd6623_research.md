## `sources/bpf-next/arch/powerpc/include/asm/kasan.h`
PowerPC KASAN layout header: it selects symbol naming (`_GLOBAL_KASAN`, `EXPORT_SYMBOL_KASAN`) based on compiler support for memintrinsic prefixing, and defines shadow-memory geometry from `PAGE_OFFSET`, `CONFIG_KASAN_SHADOW_OFFSET`, and PPC mode/config. Key symbols are `KASAN_SHADOW_SCALE_SHIFT`, `KASAN_KERN_START`, `KASAN_SHADOW_START/END`, plus init hooks such as `kasan_early_init()` and region/page-table helpers. Dependencies are `asm/page.h`, `linux/sizes.h`, and config knobs like `CONFIG_EXECMEM`, `CONFIG_PPC32`, `CONFIG_PPC_BOOK3S_64`; integration role is to keep C and asm code aligned on shadow address calculations. Risk/study note: shadow-end constants are architecture-specific and non-obvious, so any VA-space change or new MMU mode must audit these formulas and the stubbed-out non-KASAN path.

## `sources/bpf-next/arch/powerpc/include/asm/kdebug.h`
Minimal die reason enum for kernel debugging paths. It defines `enum die_val` values such as `DIE_OOPS`, `DIE_BPT`, and single-step/watchpoint cases, with no helpers or structs. Integration role is ABI-like coordination between exception/debug code and notifier/diagnostic users. Risk/study note: comment explicitly calls it “Grossly misnamed,” so treat it as a small shared reason-code namespace, not a full debug API.

## `sources/bpf-next/arch/powerpc/include/asm/kdump.h`
Crash-dump/kdump address constants and trampoline declarations for PPC. Important configuration is `CONFIG_CRASH_DUMP`, `CONFIG_NONSTATIC_KERNEL`, and `__powerpc64__`, which decide whether trampoline addresses are physical or `PAGE_OFFSET`-biased virtual addresses and whether `reserve_kdump_trampoline()` / `setup_kdump_trampoline()` are real or stubs. `KDUMP_KERNELBASE`, `KDUMP_RESERVE_LIMIT`, `KDUMP_TRAMPOLINE_START/END`, and `KDUMP_MIN_TCE_ENTRIES` are the central definitions. Risk/study note: the address-mode split between PPC64 and PPC32 is easy to misuse during early-boot or relocation work.

## `sources/bpf-next/arch/powerpc/include/asm/kexec.h`
Primary PowerPC kexec/kdump interface header, defining memory limits, architecture ID, state flags, crash helpers, and many config-gated entry points for `KEXEC_CORE`, `KEXEC_FILE`, `CRASH_DUMP`, `CRASH_RESERVE`, and `CRASH_HOTPLUG`. Core symbols include `KEXEC_*_MEMORY_LIMIT`, `KEXEC_ARCH`, `struct kimage_arch`, `relocate_new_kernel()`, crash IPI/shutdown registration, purgatory/FDT setup helpers, and crashkernel reservation helpers. Dependencies include `asm/reg.h`, `struct kimage`, `struct pt_regs`, `struct crash_mem`, and optionally `asm/book3s/64/kexec.h`; integration role is to bridge generic kexec infrastructure with PPC relocation, FDT mutation, crash capture, and platform reservation rules. Risk/study note: this header is heavily stubbed under config guards, so callers must understand which features degrade to no-ops and which symbols are macro-renamed hooks expected by generic code.

## `sources/bpf-next/arch/powerpc/include/asm/kexec_ranges.h`
Small interface for constructing/sorting crash-memory range lists. It exposes `MEM_RANGE_CHUNK_SZ` and operations on `struct crash_mem` such as `add_mem_range`, `remove_mem_range`, `get_*_memory_ranges`, and `sort_memory_ranges`. Integration role is likely shared utility for kexec-file/crashdump memory exclusion logic. Risk/study note: the header assumes `struct crash_mem` and `u64` are already visible; include ordering matters.

## `sources/bpf-next/arch/powerpc/include/asm/keylargo.h`
Large register/bit-definition header for Apple KeyLargo/Pangea/Intrepid/K2/Shasta I/O controllers. It maps feature control registers, GPIO blocks, media-bay bits, USB/audio/IDE/clock/reset controls, and chipset-specific overlaps where identical bit positions mean different things on different variants. Integration role is hardware register programming for low-level platform drivers on older PowerMac-class systems. Risk/study note: many constants intentionally alias across chip revisions, so code must branch on chipset identity rather than assuming one semantic per bit.

## `sources/bpf-next/arch/powerpc/include/asm/kfence.h`
PowerPC KFENCE hooks for pool initialization and guard-page protection. It exposes `kfence_early_init`, `kfence_disabled`, `disable_kfence()`, `arch_kfence_init_pool()`, `kfence_early_init_enabled()`, and per-arch `kfence_protect_page()` implementations: PPC64 uses `virt_to_page()` plus `__kernel_map_pages()`, while 32-bit manipulates kernel PTE presence and flushes TLBs. Dependencies are `linux/mm.h`, `asm/pgtable.h`, and PPC64 ELF ABI v1 function-prefix handling. Risk/study note: the 32-bit path relies on direct PTE twiddling and asymmetric TLB flush behavior; guard-page bugs here would be architecture-specific and hard to detect.

## `sources/bpf-next/arch/powerpc/include/asm/kgdb.h`
KGDB architecture constants for PowerPC. It defines breakpoint encoding (`BREAK_INSTR`, `arch_kgdb_breakpoint()`), register-buffer sizes (`NUMREGBYTES`, `NUMCRITREGBYTES`, `BUFMAX`), and architecture limits (`DBG_MAX_REG_NUM`) with different sizing logic for PPC64, generic PPC32, and E500. Integration role is to align remote-debug protocol register packing with PPC register files and trap instructions. Risk/study note: buffer-size formulas are configuration-sensitive and effectively protocol ABI, so adding/removing saved registers must stay synchronized with the KGDB stub implementation.

## `sources/bpf-next/arch/powerpc/include/asm/kprobes.h`
PowerPC kprobes ABI/header glue. It defines instruction and optimized-probe metadata (`kprobe_opcode_t`, `arch_specific_insn`, `arch_optimized_insn`, `kprobe_ctlblk`, `prev_kprobe`), exported optprobe template symbols, and constants like `MAX_INSN_SIZE`, `MAX_OPTIMIZED_LENGTH`, and `RELATIVEJUMP_SIZE`. Dependencies include generic kprobes, ptrace/percpu/module support, `asm/probes.h`, and text patching; integration role is architecture-specific probe decoding, emulation, detour generation, and trap handling. Risk/study note: the comment typo around “eumulated” aside, `boostable`’s tri-state meaning is subtle and optimized-probe template offsets are effectively assembly/C ABI.

## `sources/bpf-next/arch/powerpc/include/asm/kup.h`
Top-level KUAP/KUEP interface with per-subarch inclusion points. It defines access-direction flags, config-gated setup functions (`setup_kup`, `setup_kuep`, `setup_kuap`), exported policy toggles (`disable_kuep`, `disable_kuap`), and wrapper helpers such as `bad_kuap_fault`, `kuap_lock`, `kuap_save_and_lock`, and restore/assert functions that no-op when KUAP is disabled or unsupported. Dependencies are `linux/pgtable.h` plus book3s/nohash variant headers selected by config. Risk/study note: callers must tolerate many wrappers compiling away entirely; security behavior depends on `mmu_has_feature(MMU_FTR_KUAP)`, not just `CONFIG_PPC_KUAP`.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_asm.h`
Shared KVM constants for PowerPC assembly/C boundaries. It defines helper asm load/store macros, fixed VCPU size/alignment, BookE and Book3S interrupt vector numbers/priorities, guest-mode constants, resume flags, and opcode masks like `PO_XOP_OPCODE_MASK`. Integration role is stable numeric coordination between real-mode/assembly handlers and C-side KVM logic. Risk/study note: many values are architectural trap encodings, so accidental drift breaks guest entry/exit in non-obvious ways.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_book3s.h`
Core Book3S KVM data-model header. It defines BAT and VSID mapping structs, HPTE cache entries, virtual-core state (`struct kvmppc_vcore`), per-vCPU Book3S MMU/bookkeeping (`struct kvmppc_vcpu_book3s`), VSID flag constants, and a large set of external MMU/fault/interrupt/nested helpers. It also provides inline register accessors that synchronize with nested-v2 dirty/reload bookkeeping via `KVMPPC_GSID_*`. Risk/study note: this is an ABI-rich header shared across PR/HV/nested paths, so field layout and accessor side effects matter; use accessors instead of raw field writes when nested-v2 tracking is relevant.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_32.h`
Small Book3S-32 specialization header. It exposes trivial `svcpu_get/put`, page-table/segment constants (`PTE_SIZE`, `SR_INVALID`, `PTE_*`, `SID_SHIFT`, `ESID_MASK`, `VSID_MASK`, `VPN_SHIFT`), and is primarily consumed by 32-bit KVM MMU code. Integration role is to keep shadow-vCPU and classic PPC hash-MMU encodings centralized. Risk/study note: constants here are low-level translation encodings, so any mismatch with actual 32-bit hash MMU code corrupts address translation.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_64.h`
Dense Book3S-64 HV/PR/nested-MMU support header. It defines nested guest/rmap structures, HPT size limits, HPTE lock helpers, page-size/LP encoding translators, permission helpers, rmap locking, dirty-bit utilities, transactional-memory checkpoint copy helpers, page-table walkers, nested-v2 entry points, and many HV-only MMU/debug prototypes. Dependencies include bitops, hash MMU constants, feature checks, opcodes, PTE walking, and KVM host types. Risk/study note: many helpers encode POWER7/8/9 HPTE semantics and real-mode concurrency rules; these are performance-critical and correctness-sensitive, especially `try_lock_hpte()`, `compute_tlbie_rb()`, and rmap iteration macros.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_asm.h`
Assembly/C boundary definitions for Book3S KVM handlers. In asm mode, `DO_KVM` expands exception trampolines only for handled vectors under `CONFIG_KVM_BOOK3S_HANDLER`; in C mode it defines `struct kvm_split_mode`, `struct kvmppc_host_state`, and `struct kvmppc_book3s_shadow_vcpu` used in PACA and shadow-state handling. Integration role is to keep real-mode exception code and host/guest save areas synchronized. Risk/study note: field layout here is consumed by assembly, so structure changes require matching offset updates elsewhere.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_book3s_uvmem.h`
Config-gated interface for PPC secure guest ultravisor memory handling. When `CONFIG_PPC_UV` is enabled it declares init/free, availability, memslot setup/teardown, SVM page-in/page-out/init calls, and helpers for page transfer and drop logic; otherwise it provides stubbed failures (`H_UNSUPPORTED`, `-EFAULT`, false). Integration role is optional secure-guest backing for Book3S HV KVM. Risk/study note: callers must distinguish “feature unavailable” stub returns from operational errors, since the non-UV build silently compiles the API but changes semantics.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_booke.h`
BookE-side KVM register accessor header. It defines LPID count and `EHPRIV` instruction constants, plus straightforward inline getters/setters for GPR/CR/XER/CTR/LR/PC/FPR, fault address (`fault_dear`), endian decision, and magic-page support. Integration role is the simpler BookE counterpart to Book3S register access APIs. Risk/study note: unlike Book3S, these accessors have no nested dirty/reload side effects, so shared code must not assume uniform behavior across subarchitectures.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_booke_hv_asm.h`
Assembly-only BookE HV exception redirection macro header. `DO_KVM` checks guest-state via feature-fixup machinery and branches to `kvmppc_handler_<intno>_<srr1>` when `CONFIG_KVM_BOOKE_HV` and CPU HV support are present. Integration role is early exception interception for guest context on embedded HV-capable cores. Risk/study note: it assumes very specific register/save-state conventions documented in comments; handler ABI mismatches here are catastrophic.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_fpu.h`
Prototype header for software-emulated PPC floating-point operations used by KVM. It declares single-precision `fps_*`, double-precision `fpd_*` families via macros, compare helpers, and conversion helpers `kvm_cvt_fd` / `kvm_cvt_df`. Integration role is instruction emulation for guests lacking direct execution or during MMIO/emulation paths. Risk/study note: these signatures form a mini emulation ABI around `fpscr`, `cr`, and register storage; consumers must pass correctly typed register buffers.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_guest.h`
Tiny guest-detection header. With `CONFIG_PPC_PSERIES` or `CONFIG_KVM_GUEST`, it declares a static key `kvm_guest`, `is_kvm_guest()`, and `check_kvm_guest()`; otherwise it compiles to constant false/zero. Integration role is fast paravirtual guest detection for PPC paths. Risk/study note: static-key gating makes this cheap at runtime, but code must still handle the compile-time stub case.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_host.h`
Main PowerPC KVM host architecture header, defining most persistent VM/VCPU/IRQ/MMU state. Important content includes `struct kvm_arch`, `struct kvm_vcpu_arch`, stats structs, memslot/rmap/HPTE structures, VPA/MMU abstractions, nested-v2 IO config, interrupt controller integration, MMIO caching, timing accumulators, and many PowerPC-specific state flags and constants. Dependencies are broad: generic KVM types, processor/page/cache/HV/MMU headers, and many config gates for Book3S HV/PR, XICS/XIVE, MPIC, TM, etc.; integration role is the architectural contract between generic KVM core and PPC implementations. Risk/study note: this header is layout-critical and highly config-fragmented, so field presence, endian handling in shared regs, and real-mode interactions must be audited before any structural change.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_para.h`
Paravirtual guest interface wrapper for PPC guests. It uses `is_kvm_guest()` from `kvm_guest.h`, includes the UAPI header, and implements `kvm_para_available()`, `kvm_arch_para_features()` via `epapr_hypercall0_1(KVM_HC_FEATURES)`, plus no-op hints/paused helpers. Integration role is guest-side feature discovery. Risk/study note: feature probing depends on both build-time `CONFIG_KVM_GUEST` and runtime guest detection.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_ppc.h`
Top-level PPC KVM API header connecting generic KVM code to PPC emulation, MMU, interrupt, HPT, RTAS, XICS/XIVE, nested, and shared-register helpers. It defines emulation result enums, instruction/MMIO helpers, large `struct kvmppc_ops`, instruction fetch/byteswap logic in `kvmppc_get_last_inst()`, bitfield helpers, host-IPI ordering helpers for HV, and many config-gated inline fallbacks. Integration role is the functional façade over the large state definitions in `kvm_host.h` and subarch headers. Risk/study note: this header mixes pure API with subtle memory-ordering rules and endian-sensitive shared-register accessors, so it is easy to misuse by bypassing helper functions.

## `sources/bpf-next/arch/powerpc/include/asm/kvm_types.h`
Very small build/config header defining `KVM_SUB_MODULES` based on whether PR and/or HV Book3S-64 KVM are modular. Integration role is module dependency metadata/configuration sharing. Risk/study note: it is purely preprocessor output, so consumers should not expect runtime behavior.

## `sources/bpf-next/arch/powerpc/include/asm/libata-portmap.h`
PowerPC-specific libata mapping macros. `ATA_PRIMARY_IRQ(dev)` and `ATA_SECONDARY_IRQ(dev)` delegate to `pci_get_legacy_ide_irq(dev, channel)`. Integration role is to adapt generic ATA code to platform PCI legacy IRQ lookup. Risk/study note: behavior depends entirely on platform `machdep` implementation of legacy IDE IRQ mapping.

## `sources/bpf-next/arch/powerpc/include/asm/linkage.h`
ABI-v1-only syscall/linkage asm helpers. Under `CONFIG_PPC64_ELF_ABI_V1` it defines `cond_syscall()` and `SYSCALL_ALIAS()` macros that emit `.weak`, `.globl`, and dotted-function symbol aliases. Integration role is symbol-level compatibility for syscall stubs and aliases on the old PPC64 ELF ABI. Risk/study note: dotted symbol handling is PPC64 ABI-specific and easy to overlook when touching assembly/linkage.

## `sources/bpf-next/arch/powerpc/include/asm/livepatch.h`
Minimal livepatch support hook. On `CONFIG_LIVEPATCH_64`, `klp_init_thread_info()` seeds `task_thread_info(p)->livepatch_sp` from `end_of_stack(p) + 1`; otherwise it is a stub. Integration role is per-thread livepatch stack-state initialization. Risk/study note: the `+ 1` is semantically tied to `STACK_END_MAGIC`, so stack-layout changes must preserve that assumption.

## `sources/bpf-next/arch/powerpc/include/asm/local.h`
PowerPC implementation of `local_t`: PPC64 gets irq/PMU-masked non-atomic local ops implemented by direct updates with `powerpc_local_irq_pmu_save/restore`, while non-PPC64 falls back to `asm-generic/local.h`. Important symbols are `local_add/sub`, return variants, cmpxchg/xchg/try_cmpxchg, and `local_add_unless`. Integration role is per-CPU local counter support optimized for PPC64 semantics. Risk/study note: these are only locally atomic via interrupt masking, not SMP-global atomics.

## `sources/bpf-next/arch/powerpc/include/asm/lppaca.h`
Definitions for the PAPR logical partition per-processor area and SLB shadow buffer on Book3S systems. `struct lppaca` documents shared hypervisor/OS fields such as yield state, dispatch timing, register-in-use flags, and DTL index; helpers include `lppaca_of(cpu)` and `lppaca_shared_proc()` on pSeries. Integration role is PPC64 hypervisor ABI/state-sharing for pSeries/KVM-like environments. Risk/study note: the structure size/alignment/non-crossing constraints are externally imposed ABI requirements, so field/layout changes are extremely sensitive.

## `sources/bpf-next/arch/powerpc/include/asm/lv1call.h`
PS3 LV1 hypercall declaration machinery plus a long generated call table. The macro system expands wrappers like `lv1_allocate_memory()` to underscored assembly implementations with typed input/output argument lists; dependencies are basic types/export macros and, externally, `lv1call.S`. Integration role is a strongly patterned C/asm ABI layer for the PS3 hypervisor. Risk/study note: the macros are dense but systematic; adding/changing a call means preserving both naming conventions and the exact in/out arity encoding.

## `sources/bpf-next/arch/powerpc/include/asm/machdep.h`
Central platform dispatch table for PowerPC machines. `struct machdep_calls` aggregates hooks for architecture setup, IRQs, PCI, RTC, power, machine check, kexec, suspend, random seed, and many platform quirks; helper macros like `define_machine()` and `machine_*_initcall()` build machine-scoped initcall registration. Integration role is the architecture’s main indirection layer between common code and board/platform implementations. Risk/study note: many hooks are optional, so call sites must tolerate NULL function pointers and distinguish platform-required from best-effort callbacks.

## `sources/bpf-next/arch/powerpc/include/asm/macio.h`
MacIO bus/device/driver definitions for Apple ASIC-backed devices. It defines `struct macio_bus`, `struct macio_dev`, resource/IRQ accessor helpers, driver registration APIs, and a `struct macio_driver` with probe/remove/PM hooks. Dependencies include OF/platform-device infrastructure and optionally PCI; integration role is a custom bus layer over MacIO ASIC children. Risk/study note: `macio_dev` embeds a `platform_device`, so lifetime/resource management crosses MacIO and generic platform-device rules.

## `sources/bpf-next/arch/powerpc/include/asm/mc146818rtc.h`
RTC access macros for MC146818-style devices. It provides `RTC_PORT`, `RTC_ALWAYS_BCD`, `CMOS_READ`, and `CMOS_WRITE` using port I/O helpers from `asm/io.h`. Integration role is machine-dependent RTC register access shared by generic RTC code. Risk/study note: this assumes index/data access through ISA-like ports even on PPC platforms; alternate machines must override `RTC_PORT`.

## `sources/bpf-next/arch/powerpc/include/asm/mce.h`
Machine check exception data-model and API header. It defines severity/initiator/type/class enums, detailed union payloads inside `struct machine_check_event`, queue container `struct mce_info`, and helpers/prototypes for saving, fetching, printing, processing, notifier registration, irq-work, and early real-mode recovery handlers. Integration role is standardized capture/reporting of PPC machine-check state across kernel, notifier, and possibly guest contexts. Risk/study note: event structs are effectively diagnostic ABI; changes must preserve producer/consumer agreement, especially around bitfields and optional address fields.

## `sources/bpf-next/arch/powerpc/include/asm/mediabay.h`
Simple media-bay API for older PowerBook-style systems. It defines media-bay content codes (`MB_FD`, `MB_CD`, `MB_PCI`, `MB_NO`) and, under `CONFIG_PMAC_MEDIABAY`, functions to query or temporarily lock media-bay callbacks for ATA initialization. Integration role is coordination between MacIO/media-bay hardware and drivers such as ATA. Risk/study note: without the config enabled everything degrades to stubs returning `MB_NO`, so feature detection must not rely only on API presence.

## `sources/bpf-next/arch/powerpc/include/asm/mem_encrypt.h`
Secure-memory helper header for PPC secure guests. It exposes `force_dma_unencrypted()` as `is_secure_guest()`, plus prototypes `set_memory_encrypted()` and `set_memory_decrypted()`. Dependencies are `asm/svm.h` and a secure-guest concept supplied elsewhere. Risk/study note: DMA policy is inverted compared with some other architectures; code using this helper should read it literally rather than assume x86-like SME semantics.

## `sources/bpf-next/arch/powerpc/include/asm/membarrier.h`
Architecture hook for membarrier on context switch. `membarrier_arch_switch_mm()` conditionally issues `smp_mb()` only when expedited membarrier states are active and a real process-to-process switch occurs. Integration role is fulfilling membarrier ordering guarantees with minimal overhead. Risk/study note: the fast path depends on subtle scheduler/MM lifetime reasoning captured in comments; barrier changes here are concurrency-sensitive.

## `sources/bpf-next/arch/powerpc/include/asm/mman.h`
PowerPC64-specific mmap protection validation helpers. It defines `arch_calc_vm_prot_bits()` and `arch_validate_prot()` for `PROT_SAO` and optional pkey bits, gated by `CONFIG_PPC64`, `BUILD_VDSO`, `CONFIG_PPC_MEM_KEYS`, CPU features, and firmware features. Integration role is translating user `mmap/mprotect` flags into PPC VM flags with platform validation. Risk/study note: `PROT_SAO` acceptance depends on both CPU capability and LPAR policy, so failures may be firmware-config dependent.

## `sources/bpf-next/arch/powerpc/include/asm/mmiowb.h`
MMIO write-barrier wiring for PowerPC. Under `CONFIG_MMIOWB` it maps `arch_mmiowb_state()` to PACA storage and defines `mmiowb()` as `mb()`, then includes generic fallback logic. Integration role is ordering posted MMIO writes in lockless/relaxed patterns tracked by generic MMIOWB infrastructure. Risk/study note: this is thin but architecture-critical; PACA availability and full-barrier choice are the key assumptions.

## `sources/bpf-next/arch/powerpc/include/asm/mmu.h`
Primary PowerPC MMU capability and page-size taxonomy header. It defines the `MMU_FTR_*` feature bitset, per-CPU default/possible/always feature composition, jump-label-accelerated `mmu_has_feature()`, radix/hash helpers, strict RWX helpers, page-size indices, and various init/cleanup declarations. Dependencies span CPU tables, page definitions, jump labels, and subarch MMU headers; integration role is the central feature-discovery ABI for PPC MMU code. Risk/study note: feature bits are used in both C and asm fixups, so reassigning them or altering `MMU_FTRS_POSSIBLE/ALWAYS` has broad fallout.

## `sources/bpf-next/arch/powerpc/include/asm/mmu_context.h`
MMU context management interface for PPC processes and, indirectly, copro/KVM invalidation behavior. It declares context init/destroy/switch APIs, SPAPR TCE/IOMMU mm helpers, Book3S-64 radix/hash switch logic, extended-context allocation, active CPU/copro/VAS window accounting, nested-radix invalidation hooks, `switch_mm()` wrappers, and pkey-related VMA access helpers. Integration role is tying process address-space context lifecycle to PPC MMU hardware, IOMMU, pkeys, and KVM/nest-MMU flushing. Risk/study note: this header mixes normal task MM switching with specialized copro/nested invalidation rules, so reference-count and flush ordering bugs are a real hazard.

## `sources/bpf-next/arch/powerpc/include/asm/mmzone.h`
Very small NUMA/memory-hotplug declarations. On NUMA builds it exposes `numa_cpu_lookup_table`, `node_to_cpumask_map`, and memory-hotplug max helpers; otherwise `memory_hotplug_max()` defaults to `memblock_end_of_DRAM()`. Integration role is arch-specific glue for generic memory/NUMA code. Risk/study note: there is almost no policy here; it is mostly declaration surface.

## `sources/bpf-next/arch/powerpc/include/asm/module.h`
PowerPC module-loader architecture metadata. It defines 32-bit PLT entries, `struct mod_arch_specific` fields for PPC64 stubs/TOC/GOT/percpu/opd and 32-bit PLT sections, emits empty module sections via inline asm, and declares ftrace module-finalization helpers. Integration role is relocation/linkage support for PPC modules, including ABI-v1 descriptors and dynamic ftrace trampolines. Risk/study note: these fields and section names are tightly coupled to module loader and relocation code, so even small naming/layout changes are ABI-sensitive.

## `sources/bpf-next/arch/powerpc/include/asm/module.lds.h`
Tiny linker-script fragment forcing `.toc` alignment and collecting `.got`/`.toc` into a dedicated section. Integration role is PPC module/linker support, likely for PPC64 TOC expectations. Risk/study note: linker-script snippets are easy to overlook but affect relocation correctness.

## `sources/bpf-next/arch/powerpc/include/asm/mpc5121.h`
SoC register map and helper declarations for MPC512x. It defines structs for reset, clock control, LPC, LPB FIFO, request descriptors, and several operational constants for SCLPC/LPBFIFO. Integration role is low-level register programming and DMA-style request submission (`mpc512x_lpbfifo_submit`) for embedded Freescale/NXP hardware. Risk/study note: these structs are memory-mapped register layouts, so packing/order assumptions must match the hardware manual exactly.

## `sources/bpf-next/arch/powerpc/include/asm/mpc52xx.h`
Large MPC52xx SoC hardware definition header. It provides SVR IDs, register-map structs for memory mapping, SDRAM, SDMA, GPT, GPIO, XLB, CDM, interrupt controller, and exposes board/system helpers for setup, PCI, timers, IRQs, restart, and PM. Integration role is platform support for MPC52xx-class embedded boards. Risk/study note: like other SoC headers, the register layouts are hardware ABI; many helpers are config-gated, especially PCI and PM paths.

## `sources/bpf-next/arch/powerpc/include/asm/mpc52xx_psc.h`
Shared programmable serial controller register/bit definitions for MPC52xx/MPC512x/MPC5125. It defines PSC status/command/FIFO/mode/SICR constants plus multiple register-layout structs (`mpc52xx_psc`, `mpc52xx_psc_fifo`, `mpc512x_psc_fifo`, `mpc5125_psc`) to support UART, AC97, IR, I2S, SPI, and related modes. Integration role is common hardware interface across several PSC-consuming drivers. Risk/study note: the same PSC block supports many protocols; correct mode/clock selection is entirely driver-enforced.

## `sources/bpf-next/arch/powerpc/include/asm/mpc5xxx.h`
Small helper header for MPC5xxx bus-frequency queries. It declares `mpc5xxx_fwnode_get_bus_frequency()` and an inline device-based wrapper `mpc5xxx_get_bus_frequency()`. Integration role is property-based clock discovery for MPC5xxx drivers. Risk/study note: it depends on `dev_fwnode(dev)` property plumbing rather than hardcoded OF-only access.

## `sources/bpf-next/arch/powerpc/include/asm/mpc6xx.h`
Single-purpose declaration header exposing `mpc6xx_enter_standby()`. Integration role is a narrow CPU power-state hook for MPC6xx-family support. Risk/study note: no config guards or context hints are provided here, so callers need external knowledge of valid usage.

## `sources/bpf-next/arch/powerpc/include/asm/mpc85xx.h`
Identifier/macro header for MPC85xx-family SoCs. It provides revision extractors (`SVR_REV`, `SVR_MAJ`, `SVR_MIN`, `SVR_SOC_VER`) and a long list of SVR constants for many P/T/C/B/G families. Integration role is SoC detection and feature branching in board/platform code. Risk/study note: these are raw numeric IDs; any new silicon support usually starts by extending this list.
