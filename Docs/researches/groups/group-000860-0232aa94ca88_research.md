## `sources/bpf-next/arch/riscv/kvm/aia.c`
- Purpose: top-level RISC-V KVM AIA support for guest interrupt state, host guest-external-interrupt line allocation, per-CPU enable/disable, and global feature bring-up/teardown.
- Important symbols: `struct aia_hgei_control` tracks per-CPU HGEI ownership and free bitmap; `kvm_riscv_aia_nr_hgei`, `kvm_riscv_aia_max_ids`, and static key `kvm_riscv_aia_available` define runtime capability; `aia_hvictl_value()` encodes `HVICTL`.
- CSR/state handling: `kvm_riscv_vcpu_aia_load/put()` save/restore guest AIA CSRs via direct CSR access or NACL shared-memory CSR helpers; `kvm_riscv_vcpu_aia_get_csr/set_csr()` expose the guest AIA CSR struct as a flat register array with `array_index_nospec()`.
- Interrupt path: `kvm_riscv_vcpu_aia_has_interrupts()` combines pending virtual interrupt bits with IMSIC state; `kvm_riscv_vcpu_aia_update_hvip()` writes `HVIPH` on RV32 and programs `HVICTL` based on `IRQ_VS_EXT`.
- HGEI management: `kvm_riscv_aia_alloc_hgei/free_hgei()` allocate per-CPU guest interrupt files and derive VS-file MMIO VA/PA from IMSIC local config; `hgei_interrupt()` kicks owning VCPUs for asserted HGEI bits.
- Integration role: this is the coordinator between generic VCPU interrupt flow, the APLIC model, the IMSIC model, and host interrupt controller setup.
- Risks/study notes: many paths are split by `CONFIG_32BIT`; hardware vs emulation behavior depends on both `kvm_riscv_aia_available()` and `kvm_riscv_aia_initialized(kvm)`; HGEI release in `kvm_riscv_aia_disable()` deliberately drops the lock before IMSIC release to avoid lock-order issues.

## `sources/bpf-next/arch/riscv/kvm/aia_aplic.c`
- Purpose: software model of the guest APLIC MMIO block, including per-source configuration, pending/enabled state, target routing, and MSI generation into IMSIC.
- Important symbols: `struct aplic_irq` stores `sourcecfg`, packed state bits, and `target`; `struct aplic` owns the KVM MMIO device, `domaincfg`, `genmsi`, IRQ count/word count, and IRQ array.
- MMIO model: `aplic_mmio_read_offset()` and `aplic_mmio_write_offset()` decode APLIC register layout using `APLIC_*` offsets and masks; many registers are read-only or write-filtered to match the hardware contract.
- Injection logic: `kvm_riscv_aia_aplic_inject()` updates edge/level source state, converts pending+enabled into MSI delivery, and clears pending on injection; `aplic_update_irq_range()` re-scans all sources after MMIO writes.
- Dependencies: uses `kvm_io_device`, `kvm_io_bus_register_dev()`, and `kvm_riscv_aia_inject_msi_by_id()`; routing target fields are parsed with APLIC hart/guest/EIID masks.
- Integration role: this is the guest-visible interrupt controller frontend for wired IRQ sources, feeding the per-VCPU IMSIC backend.
- Risks/study notes: heavy per-IRQ locking keeps state simple but makes whole-range rescans potentially expensive; `CLRIP` reads expose input state, not pending state, matching this implementation’s interpretation of the spec-visible register behavior; guest index is masked out of `GENMSI` writes.

## `sources/bpf-next/arch/riscv/kvm/aia_device.c`
- Purpose: KVM device API surface for AIA, handling userspace configuration, address programming, initialization, and APLIC/IMSIC attribute dispatch.
- Important symbols: `aia_create()` flips `kvm->arch.aia.in_kernel`; `aia_config()` validates mode, ID/source counts, and address geometry parameters; `aia_init()` performs the real irqchip instantiation.
- Configuration rules: writes are rejected after initialization; HW-accelerated/auto modes require non-zero host HGEI lines; IDs/sources/group/hart/guest geometry are range-checked against `kvm_riscv_aia_max_ids` and KVM ABI limits.
- IMSIC address math: `aia_imsic_ppn()` normalizes away hart/guest/group bits to ensure all VCPUs share a consistent base; `aia_imsic_hart_index()` derives the logical hart index embedded in the IMSIC GPA.
- Dependencies: uses `copy_{from,to}_user()`, `kvm_device_attr`, `kvm_riscv_aia_aplic_*`, and `kvm_riscv_aia_imsic_rw_attr()/has_attr()`.
- Integration role: userspace must drive this file’s ABI before AIA-backed VCPU execution works; it bridges KVM device ioctls to the internal AIA/APLIC/IMSIC implementations.
- Risks/study notes: `aia_create()` rejects creation after any VCPU has run once; `aia_init()` partially initializes APLIC before iterating VCPUs and explicitly unwinds IMSIC/APLIC state on failure.

## `sources/bpf-next/arch/riscv/kvm/aia_imsic.c`
- Purpose: IMSIC backend for guest MSI delivery, supporting a software-resident interrupt file (`swfile`) and an optionally hardware-backed VS-file mapped through HGEI.
- Important symbols: `struct imsic_mrif` mirrors IMSIC EIP/EIE/EITHRESHOLD/EIDELIVERY state; `struct imsic` tracks MMIO device, MSI counts, VS-file placement, SW-file storage, and locking.
- CSR access helpers: macro-generated `imsic_eix_read/swap/write/set()` efficiently access `IMSIC_EIP*` and `IMSIC_EIE*` via `VSISELECT/VSIREG`; `imsic_mrif_rmw()` is the software register RMW engine.
- VS-file migration: `kvm_riscv_vcpu_aia_imsic_update()` moves a VCPU between CPUs, allocates a new HGEI-backed VS-file when possible, remaps guest GPA to that physical file, migrates state from old VS-file or SW-file, and updates `HSTATUS.VGEIN`.
- SW-file mode: `imsic_swfile_update()` OR-merges state into software memory and calls `imsic_swfile_extirq_update()` to reflect pending external interrupt state through `IRQ_VS_EXT`.
- Dependencies: relies on `kvm_riscv_aia_alloc_hgei/free_hgei()`, G-stage `ioremap/iounmap`, KVM MMIO bus registration, and cross-CPU execution via `on_each_cpu_mask()`.
- Integration role: this is the actual MSI sink for APLIC `GENMSI`, in-kernel MSI injection, guest CSR emulation, and hardware-accelerated delivery when host resources exist.
- Risks/study notes: concurrency is subtle around `vsfile_lock`, `swfile_extirq_lock`, and producer redirection during VS-file release; `guest_index` support is currently limited in `kvm_riscv_vcpu_aia_imsic_inject()` to guest index 0 and SETIPNUM writes only; there are explicit TODOs for IOMMU mapping maintenance.

## `sources/bpf-next/arch/riscv/kvm/gstage.c`
- Purpose: generic RISC-V G-stage page-table walker/updater for KVM, including leaf lookup, mapping, huge-page splitting, unmapping, write-protection, and mode detection.
- Important symbols: `kvm_riscv_gstage_max_pgd_levels` is runtime-detected; `gstage_pte_index()` and `gstage_pte_page_vaddr()` are the basic walker helpers; `gstage_tlb_flush()` issues appropriate GVMA fences.
- Mapping logic: `kvm_riscv_gstage_map_page()` picks a level from page size, handles existing mappings, splits huge mappings when dirty logging requires 4K granularity, and updates permissions without remapping when PFN is unchanged.
- Structural ops: `kvm_riscv_gstage_set_pte()` allocates intermediate tables from `kvm_mmu_memory_cache`; `kvm_riscv_gstage_split_huge()` materializes child entries from a huge PTE; `kvm_riscv_gstage_op_pte()` recursively clears or write-protects mappings.
- Dependencies: uses architecture paging macros, HFENCE helpers from `tlb.c`, and KVM MMU memory caches.
- Integration role: central page-table engine used by `mmu.c` for GPA fault mapping, IO remap, dirty logging, and teardown.
- Risks/study notes: huge-page recovery is intentionally deferred when dirty logging is disabled; recursive clear frees child page tables with `put_page()` after zeroing parents; mode detection in `kvm_riscv_gstage_mode_detect()` relies on probing `HGATP` modes and requires non-`OFF` support.

## `sources/bpf-next/arch/riscv/kvm/isa.c`
- Purpose: translation and policy layer between KVM’s RISC-V ISA extension IDs and the host/kernel extension namespace, plus guest enable/disable policy checks.
- Important symbols: `kvm_isa_ext_arr[]` maps KVM extension indices to `RISCV_ISA_EXT_*`; `kvm_riscv_base2isa_ext()` reverses single-letter base-extension lookup.
- Host probing: `__kvm_riscv_isa_check_host()` validates an extension and returns the guest-visible base extension ID; `SMNPM` is special-cased to probe host `SSNPM`.
- Policy: `kvm_riscv_isa_enable_allowed()` blocks guest `H`, gates `SSCOFPMF` on host `SSAIA`, gates `SVADU` on host young-bit hardware support, and defers vector policy to `riscv_v_vstate_ctrl_user_allowed()`.
- Disable policy: `kvm_riscv_isa_disable_allowed()` marks many architectural or always-on extensions as non-disableable, allows `SSAIA` disable only with `SMSTATEEN`, and constrains `SVADE` disable to hosts that support `SVADU`.
- Integration role: used by VCPU setup and one-reg ISA configuration code to ensure guest-visible ISA is host-backed and policy-compliant.
- Risks/study notes: this file is policy-heavy rather than mechanism-heavy; callers must distinguish KVM extension IDs from guest/base extension IDs.

## `sources/bpf-next/arch/riscv/kvm/main.c`
- Purpose: module-level KVM bring-up/teardown for RISC-V, including host capability checks, nested acceleration init, G-stage mode detection, AIA init, vendor quirks, and KVM core registration.
- Important symbols: static key `kvm_riscv_vsstage_tlb_no_gpa`; `kvm_riscv_setup_vendor_features()` enables it for a specific Andes AX66 signature.
- CPU virtualization hooks: `kvm_arch_enable_virtualization_cpu()` enables NACL, programs delegation/counter CSRs, clears `HVIP`, and enables AIA; the disable path clears guest-visible interrupt/delegation state before disabling NACL.
- Init flow: requires hypervisor extension, SBI >= 0.2, and SBI RFENCE; probes NACL first, then G-stage mode, VMID support, and AIA.
- Dependencies: `kvm_riscv_nacl_*`, `kvm_riscv_gstage_mode_detect()`, `kvm_riscv_aia_init()`, SBI helpers, and KVM core `kvm_init()/kvm_exit()`.
- Integration role: this is the architecture entry point that decides whether the rest of the KVM/RISC-V stack is usable and which optional acceleration paths are active.
- Risks/study notes: teardown order matters (`aia_exit` before `nacl_exit`); vendor quirk only affects VS-stage TLB sanitization behavior later in `tlb.c`.

## `sources/bpf-next/arch/riscv/kvm/mmu.c`
- Purpose: higher-level MMU integration on top of `gstage.c`, covering guest memory faults, IO remap/unmap, dirty logging, memslot validation, aging, and HGATP programming.
- Important symbols: `kvm_riscv_mmu_ioremap()` builds noncached G-stage mappings page-by-page; `kvm_riscv_mmu_map()` is the main fault path from HVA to G-stage PTE.
- Fault mapping flow: validates VMA/page size, snapshots `mmu_invalidate_seq`, resolves PFNs via `__kvm_faultin_pfn()`, optionally upgrades to THP-sized mappings, and installs writable or read-only G-stage entries depending on dirty logging and write access.
- Dirty logging: `mmu_wp_memory_region()` and `kvm_arch_mmu_enable_log_dirty_pt_masked()` write-protect mapped ranges; `kvm_arch_commit_memory_region()` applies that after memslot updates.
- Memslot validation: `kvm_arch_prepare_memory_region()` rejects GPA ranges beyond G-stage address space, rejects writable mappings atop read-only VMAs, and forbids dirty logging for `VM_PFNMAP` IO regions.
- Dependencies: `gstage.c`, host VMA/page-table inspection helpers, KVM MMU cache, and TLB flush helpers.
- Integration role: sits between KVM fault handling in `vcpu_exit.c` and low-level G-stage page-table operations.
- Risks/study notes: `kvm_unmap_gfn_range()` may run with or without taking `mmu_lock`; THP promotion only occurs when HVA/GPA alignment and memslot boundaries make PMD mappings safe.

## `sources/bpf-next/arch/riscv/kvm/nacl.c`
- Purpose: Nested Acceleration (NACL) runtime support, including feature detection, per-CPU shared memory allocation, SBI shmem registration, and HFENCE queueing helpers.
- Important symbols: static keys `kvm_riscv_nacl_available`, `*_sync_csr_available`, `*_sync_hfence_available`, `*_sync_sret_available`, `*_autoswap_csr_available`; per-CPU `struct kvm_riscv_nacl`.
- Bring-up/teardown: `kvm_riscv_nacl_init()` probes SBI NACL, enables static keys, probes features, and allocates per-CPU shared memory pages; `kvm_riscv_nacl_exit()` frees those pages.
- CPU entry hooks: `kvm_riscv_nacl_enable()` registers this CPU’s shared-memory PA with SBI; `kvm_riscv_nacl_disable()` disables shared memory with `SBI_SHMEM_DISABLE`.
- HFENCE support: `__kvm_riscv_nacl_hfence()` finds a free shmem entry, optionally forces `nacl_sync_hfence(-1UL)` retries, and writes control/page parameters in little-endian form.
- Integration role: optional acceleration layer used by VCPU CSR save/restore, guest entry/exit, and TLB/HFENCE operations throughout the KVM stack.
- Risks/study notes: if no free HFENCE slot exists after retries, the code only warns; all per-CPU state assumes NACL shared memory is enabled on the executing CPU.

## `sources/bpf-next/arch/riscv/kvm/tlb.c`
- Purpose: local and remote TLB/HFENCE machinery for G-stage and VS-stage invalidations, with optional SvINVAL and NACL acceleration paths.
- Important symbols: `has_svinval()` gates HINVAL vs HFENCE instruction sequences; `make_xfence_request()` is the fan-out helper for per-VCPU request delivery with optional queued fence metadata.
- Local fence helpers: `kvm_riscv_local_hfence_gvma_*` and `kvm_riscv_local_hfence_vvma_*` issue page-range or full invalidations, temporarily swapping `HGATP` for VS-stage cases.
- Request queueing: `vcpu_hfence_enqueue/dequeue()` manage a fixed-size per-VCPU queue in `vcpu->arch`; if enqueue fails, request escalation falls back to broader flush requests.
- Runtime integration: `kvm_riscv_local_tlb_sanitize()` flushes stale VMID-tagged entries when a VCPU migrates CPUs; process helpers apply queued requests using NACL or direct instructions.
- Dependencies: KVM request bits, VMID helpers, per-VCPU PMU accounting for fence events, and static key `kvm_riscv_vsstage_tlb_no_gpa`.
- Risks/study notes: queue overflow intentionally widens the flush scope; range-based invalidation falls back to full flush when the range would exceed one page-table’s worth of entries.

## `sources/bpf-next/arch/riscv/kvm/trace.h`
- Purpose: tracepoint definitions for guest entry and exit.
- Important symbols: `TRACE_EVENT(kvm_entry)` records guest PC from `vcpu->arch.guest_context.sepc`; `TRACE_EVENT(kvm_exit)` records `sepc/scause/stval/htval/htinst` from `struct kvm_cpu_trap`.
- Dependencies: standard Linux tracepoint framework and inclusion model via `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE`.
- Integration role: included with `CREATE_TRACE_POINTS` in `vcpu.c`, providing the run-loop trace hooks around guest entry/exit.
- Risks/study notes: only two tracepoints are defined here; the include guard comment has a typo (`_TRACE_RSICV_KVM_H`) but the actual macro logic is correct.

## `sources/bpf-next/arch/riscv/kvm/vcpu.c`
- Purpose: core VCPU lifecycle and run loop for RISC-V KVM, covering creation/reset/destruction, interrupt bookkeeping, CSR/context load/save, request processing, and guest entry/exit orchestration.
- Important symbols: per-CPU `kvm_former_vcpu` enables a CSR/HGATP restore fast path; `kvm_vcpu_stats_desc` exposes VCPU stats; `kvm_riscv_reset_vcpu()` centralizes full architectural reset.
- Lifecycle: `kvm_arch_vcpu_create()` initializes ISA/config, vector/FP/timer/PMU/AIA/SBI subsystems and then resets; destroy path unwinds in the reverse direction.
- Interrupt model: `kvm_riscv_vcpu_set_interrupt()/unset_interrupt()` update `irqs_pending` plus a mask used by `kvm_riscv_vcpu_flush_interrupts()`; `kvm_riscv_vcpu_sync_interrupts()` reads back guest-modified interrupt state from hardware CSRs.
- Context switching: `kvm_arch_vcpu_load()` programs config CSRs, guest CSRs, HGATP, AIA, timer, FP, and vector state; `kvm_arch_vcpu_put()` saves them back, using NACL CSR shmem when available.
- Run loop: `kvm_arch_vcpu_ioctl_run()` handles user-return completions, request processing, VMID updates, AIA updates, guest-entry checks, tracepoints, timed guest execution, exit sync, and trap dispatch to `kvm_riscv_vcpu_exit()`.
- Dependencies: almost every visible subsystem: MMU, AIA, NACL, timer, FP/vector, PMU, SBI, tracepoints, and TLB helpers.
- Risks/study notes: guest entry path carefully sequences `SRCU`, interrupts, `vcpu->mode`, and request rechecks; the CSR fast path depends on `csr_dirty` being set by all state-mutating ioctls.

## `sources/bpf-next/arch/riscv/kvm/vcpu_config.c`
- Purpose: manages per-VCPU hypervisor configuration CSRs such as delegation masks, `HENVCFG`, and `HSTATEEN0`.
- Important symbols: `KVM_HEDELEG_DEFAULT` and `KVM_HIDELEG_DEFAULT` define the default delegation policy; `kvm_riscv_vcpu_config_ran_once()` derives runtime config from enabled guest ISA extensions.
- Configuration behavior: enables PBMT, SSTC, cache-block operation bits, ADUE, and AIA-related `HSTATEEN0` bits only when the corresponding guest ISA extensions are present.
- Debug interaction: `kvm_riscv_vcpu_config_guest_debug()` removes `EXC_BREAKPOINT` delegation when guest debugging is enabled so breakpoints trap to KVM/userspace instead of being delegated.
- Load path: `kvm_riscv_vcpu_config_load()` writes `HEDELEG`, `HIDELEG`, `HENVCFG`, and optionally 32-bit high halves and `HSTATEEN0`, again with direct CSR or NACL shmem writes.
- Integration role: `vcpu.c` loads this state before guest CSR restoration because later CSR behavior can depend on these config registers.
- Risks/study notes: the “ran once” hook is significant because some config bits are finalized only at first run after userspace ISA selection is complete.

## `sources/bpf-next/arch/riscv/kvm/vcpu_exit.c`
- Purpose: dispatches guest exits/traps, resolves G-stage page faults, supports unprivileged guest memory reads for emulation, and redirects traps back into the guest when appropriate.
- Important symbols: `gstage_page_fault()` resolves guest page faults either as MMIO emulation or as G-stage mappings via `kvm_riscv_mmu_map()`; `kvm_riscv_vcpu_trap_redirect()` writes VS trap CSRs and rewrites guest PC/state.
- Trap policy: illegal/misaligned/access faults are usually redirected back to guest supervisor mode if `HSTATUS.SPV` indicates a virtualized supervisor context; breakpoints exit to userspace as `KVM_EXIT_DEBUG`.
- Guest-memory emulation helper: `kvm_riscv_vcpu_unpriv_read()` temporarily swaps `HSTATUS` and `STVEC`, executes `HLV*`/`HLVX*` instructions, and captures faults through `__kvm_riscv_unpriv_trap`.
- Dependencies: MMU mapping code, MMIO helpers from `vcpu_insn.c`, SBI dispatch, and NACL-aware CSR helpers.
- Integration role: terminal stage of the VCPU run loop after raw trap capture in `vcpu.c`.
- Risks/study notes: fault address reconstruction uses `(htval << 2) | (stval & 0x3)` for guest page faults; error cases log detailed trap and guest CSR state.

## `sources/bpf-next/arch/riscv/kvm/vcpu_fp.c`
- Purpose: floating-point guest state reset, save/restore, and one-reg accessors.
- Important symbols: `kvm_riscv_vcpu_fp_reset()` sets `SR_FS_INITIAL` or `SR_FS_OFF` depending on guest `F/D`; `kvm_riscv_vcpu_guest_fp_save/restore()` only touch state when `SR_FS` indicates use.
- Host/guest switching: host save/restore paths probe host support through `kvm_riscv_isa_check_host(D/F)` and use assembly helpers for `F` or `D` context.
- Register ABI: `kvm_riscv_vcpu_get_reg_fp()/set_reg_fp()` expose `fcsr` plus `f[0..31]` for `FP_F` or `FP_D`, with size checks and extension gating.
- Dependencies: host ISA probing from `isa.c`, `array_index_nospec()`, and assembly FP context helpers not shown here.
- Integration role: used by VCPU load/put and one-reg interfaces.
- Risks/study notes: RV32/RV64 size handling is enforced through `KVM_REG_SIZE`; the code is compiled only under `CONFIG_FPU`, so callers must tolerate absence.

## `sources/bpf-next/arch/riscv/kvm/vcpu_insn.c`
- Purpose: emulates trapped virtual instructions, CSR accesses, WFI/WRS behavior, and MMIO load/store instructions.
- Important symbols: `struct insn_func` and `system_opcode_funcs[]` implement a small instruction-dispatch table; `struct csr_func` binds CSR ranges to in-kernel RMW handlers including AIA and PMU CSR support.
- CSR emulation: `csr_insn()` decodes `CSRR*` variants into `new_val`/`wr_mask`, tries in-kernel handlers first, and otherwise exits to userspace with `KVM_EXIT_RISCV_CSR`; `kvm_riscv_vcpu_csr_return()` writes back read results and advances `sepc`.
- Virtual/system instructions: `wfi_insn()` halts via `kvm_riscv_vcpu_wfi()` when unrunnable; `wrs_insn()` notifies KVM spin-wait handling; unknown system ops become injected illegal or virtual traps.
- MMIO emulation: `kvm_riscv_vcpu_mmio_load/store()` decode faulting instruction width/source-dest registers, try in-kernel `kvm_io_bus_read/write()`, and otherwise exit to userspace with populated `run->mmio`; `kvm_riscv_vcpu_mmio_return()` completes guest register writeback.
- Dependencies: guest register decode macros, unprivileged instruction fetch from `vcpu_exit.c`, KVM MMIO bus, and AIA/PMU CSR handlers.
- Integration role: handles `EXC_VIRTUAL_INST_FAULT` and MMIO fallback paths from the exit dispatcher.
- Risks/study notes: compressed-instruction handling is partial and often normalizes destination/source register fields before writeback; load-guest-page-fault during instruction fetch is intentionally retried by re-entering the guest.

## `sources/bpf-next/arch/riscv/kvm/vcpu_onereg.c`
- Purpose: implements the RISC-V KVM one-reg ABI for config/core/CSR/timer/FP/vector/ISA/SBI state and register enumeration.
- Important symbols: `kvm_riscv_vcpu_setup_isa()` seeds guest ISA from host-supported and policy-allowed extensions; `kvm_riscv_vcpu_{get,set}_reg_*()` families cover each register class.
- Config/core/CSR handling: config writes are mostly blocked after first run; core registers map guest GPRs plus `pc` and privilege mode; CSR access includes general CSR, AIA CSR, and Smstateen subsets, with `sip` specially translated to/from `hvip`.
- ISA handling: single-extension and bitmap-style multi-extension interfaces are supported; setters enforce host support and enable/disable policy from `isa.c`, and are generally only mutable before first run.
- Enumeration: `kvm_riscv_vcpu_num_regs()` and `kvm_riscv_vcpu_copy_reg_indices()` build the ABI-visible register list dynamically based on enabled extensions like `SSAIA`, `SMSTATEEN`, FP, and vector.
- Dependencies: FP/vector/timer/SBI register helpers, AIA CSR helpers, host ISA policy checks, and user-copy APIs.
- Integration role: primary register ABI used by `KVM_{GET,SET}_ONE_REG` and `KVM_GET_REG_LIST`.
- Risks/study notes: config/ISA mutability is tightly tied to `vcpu->arch.ran_atleast_once`; vector register sizes are variable and encoded from `vlenb`.

## `sources/bpf-next/arch/riscv/kvm/vcpu_pmu.c`
- Purpose: guest PMU virtualization built on Linux perf events plus synthetic firmware counters, including SBI PMU operations, HPM CSR emulation, overflow interrupt injection, and snapshot support.
- Important symbols: `struct kvm_pmu`/`struct kvm_pmc` are assumed from headers; `hw_event_perf_map[]` translates SBI hardware events to perf IDs; `kvm_riscv_pmu_overflow()` injects `IRQ_PMU_OVF`.
- Counter model: fixed counters get reserved indices and widths; programmable hardware counters are allocated from the remaining HW range; firmware counters occupy a separate synthetic range starting at `num_hw_ctrs`.
- Perf integration: `kvm_pmu_create_perf_event()` builds a pinned, guest-filtered perf event; `pmu_ctr_read()` merges accumulated software value with live perf counts; stop/start/config APIs manipulate `perf_event_enable/disable` and sample periods.
- SBI surface: implements counter enumeration/info, event probing, config-match, start/stop, snapshot shared memory setup, and firmware counter reads; `kvm_riscv_vcpu_read_hpm()` backs trapped `hpmcounter` CSR reads.
- Dependencies: host `SSCOFPMF`, perf RISC-V PMU helpers, SBI PMU ABI constants, guest interrupt injection, and guest memory access helpers.
- Integration role: supplies both guest SBI PMU virtualization and in-kernel handling for PMU CSR traps.
- Risks/study notes: PMU virtualization is disabled unless host privilege-mode filtering is available; counter index 1 is skipped because time is not serviced through perf here; snapshot handling trusts guest-provided shared-memory addresses after guest-memory read/write validation.
