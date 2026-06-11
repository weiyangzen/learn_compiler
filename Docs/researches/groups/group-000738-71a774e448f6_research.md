## `sources/bpf-next/arch/arm64/kvm/hyp/pgtable.c`
- Purpose: core EL2 page-table implementation for two domains: hyp stage-1 mappings and guest stage-2 mappings. It provides generic walkers, mapping/unmapping, permission updates, split/merge helpers, destroy paths, and VTCR/TLB support glue.
- Important symbols: `kvm_pgtable_walk()` and `__kvm_pgtable_walk()` drive recursive traversal; `kvm_pte_table()`, `kvm_init_table_pte()`, `kvm_init_valid_leaf_pte()` encode entry semantics; `hyp_set_prot_attr()`/`stage2_set_prot_attr()` translate abstract `enum kvm_pgtable_prot` into ARM64 PTE bits; `stage2_try_break_pte()` and `stage2_make_pte()` implement break-before-make with optional TLBI and refcount updates.
- Stage-1/hyp role: `kvm_pgtable_hyp_map()`, `kvm_pgtable_hyp_unmap()`, `kvm_pgtable_hyp_init()`, `kvm_pgtable_hyp_destroy()` manage EL2 private mappings, with explicit `dsb/isb`, `__tlbi_level()`, and page refcounting through `mm_ops`.
- Stage-2 role: `kvm_pgtable_stage2_map()`, `..._annotate()`, `..._unmap()`, `..._wrprotect()`, `..._mkyoung()`, `..._test_clear_young()`, `..._relax_perms()`, `..._flush()`, `..._split()` cover guest IPA mappings, invalid PTE annotations, dirty logging, AF aging, permission relaxation, cache maintenance, and block splitting.
- Dependencies/config: relies on `asm/kvm_pgtable.h`, `asm/stage2_pgtable.h`, many ARM64 feature probes (`kvm_lpa2_is_enabled()`, `cpus_have_final_cap()`, `system_supports_tlb_range()`), hypercall TLB flush entry points, and callback-driven memory management via `struct kvm_pgtable_mm_ops`.
- Integration role: this is the substrate used by higher-level MMU code for both host-owned EL2 mappings and VM stage-2 mappings. The `mm_ops` abstraction is the seam between generic walker logic and host/pKVM alloc/free/cache/TLB policy.
- Risks: correctness depends on strict BBM ordering, precise refcount accounting for table pages and annotated invalid PTEs, and optional CMO/TLBI skipping flags being used only in safe contexts. Shared-walk CAS paths return `-EAGAIN` heavily; callers must handle retry semantics correctly.
- Study notes: follow the walker callback modes first (`LEAF`, `TABLE_PRE`, `TABLE_POST`), then trace one map path and one unmap path. The stage-2 code distinguishes “software-bit-only” updates from full BBM replacement, which is central to performance and race handling.

## `sources/bpf-next/arch/arm64/kvm/hyp/vgic-v2-cpuif-proxy.c`
- Purpose: emulates trapped guest accesses to the GICv2 virtual CPU interface MMIO window (`GICV`) from EL2.
- Important symbols: `__vgic_v2_perform_cpuif_access()` is the only public entry; `__is_be()` checks guest endianness from `SPSR`/`SCTLR`.
- Behavior: reconstructs the full fault IPA from `fault_ipa` plus `HFAR` offset, validates that the access lands inside `vgic->vgic_cpu_base..+KVM_VGIC_V2_CPU_SIZE`, rejects non-32-bit or unaligned accesses, bypasses deactivation registers, and proxies reads/writes against `kvm_vgic_global_state.vcpu_hyp_va`.
- Dependencies: uses KVM trap decode helpers (`kvm_vcpu_dabt_*`), guest register accessors (`vcpu_get_reg()`/`vcpu_set_reg()`), and `readl_relaxed()`/`writel_relaxed()` on the mapped virtual CPU interface.
- Integration role: fast-path in-hyp emulation for VGICv2 CPU interface MMIO, avoiding exit to the host for common accesses while still forcing normal exit for deactivation handling.
- Risks: correctness hinges on matching guest endianness and rejecting unsupported access sizes; anything above `GIC_CPU_DEACTIVATE` intentionally falls back to the slower path.
- Study notes: this is a narrow proxy, not a full VGIC model. The interesting part is the endian compensation around guest register values versus MMIO helpers.

## `sources/bpf-next/arch/arm64/kvm/hyp/vgic-v3-sr.c`
- Purpose: EL2-side save/restore and trapped system-register emulation for the VGICv3 CPU interface.
- Important symbols: `__gic_v3_get_lr()`/`__gic_v3_set_lr()` access list registers; `__vgic_v3_save_state()`/`restore_state()` manage LR/VMCR/HCR state; `__vgic_v3_activate_traps()`/`deactivate_traps()` program SRE and trap bits; `__vgic_v3_perform_cpuif_access()` dispatches trapped ICC_* sysregs.
- APR/LR handling: helpers for AP0R/AP1R banks and priority math (`__vgic_v3_bpr_min()`, `__vgic_v3_pri_to_pre()`, `__vgic_v3_get_highest_active_priority()`) implement virtual active/pending interrupt bookkeeping entirely in EL2.
- Trap emulation: reads/writes of `ICC_IAR*`, `EOIR*`, `DIR`, `BPR*`, `PMR`, `CTLR`, `IGRPEN*`, `APxR*`, `HPPIR*`, `RPR` are handled directly when not forwarded to nested virtualization.
- Nested virtualization: `__vgic_v3_check_trap_forwarding()` inspects guest-visible `ICH_HCR_EL2`, `HFGRTR_EL2`, `HFGWTR_EL2` to decide when sysreg traps must be forwarded instead of emulated locally.
- Dependencies: GICv3 sysreg encodings/macros, KVM vcpu ESR/sysreg helpers, static branches like `vgic_v3_cpuif_trap` and `vgic_v3_has_v2_compat`, and nested-context helpers.
- Integration role: this file is the in-hyp VGICv3 CPU-interface engine used during world switch and during trapped guest ICC sysreg accesses, minimizing host exits.
- Risks: many paths depend on subtle architectural rules around EOImode, BPR/priority grouping, SRE state, and nested forwarding. LR/APR state corruption would directly break interrupt injection/ack/EOI sequencing.
- Study notes: read in three layers: world-switch state save/restore, trap activation/deactivation, then trapped ICC sysreg emulation. The priority/APR code explains most of the file’s complexity.

## `sources/bpf-next/arch/arm64/kvm/hyp/vgic-v5-sr.c`
- Purpose: VGICv5-specific save/restore helpers for APR, VMCR/ICSR, and private PPI state.
- Important symbols: `__vgic_v5_save_apr()`, `__vgic_v5_restore_vmcr_apr()`, `__vgic_v5_save_ppi_state()`, `__vgic_v5_restore_ppi_state()`, `__vgic_v5_save_state()`, `__vgic_v5_restore_state()`.
- Behavior: snapshots `SYS_ICH_APR_EL2`, `SYS_ICH_VMCR_EL2`, `SYS_ICC_ICSR_EL1`, architected/implementation-defined PPI active+pending bitmaps, enable bits, DVI routing, and per-PPI priority registers. Compat mode is explicitly disabled before restoring VMCR/APR via `SYS_ICH_VCTLR_EL2`.
- Dependencies/config: requires `linux/irqchip/arm-gic-v5.h`, assumes `VGIC_V5_NR_PRIVATE_IRQS` is a multiple of 64 and only supports 64 or 128 PPIs via `BUILD_BUG_ON`.
- Integration role: extends the VGIC world-switch path for GICv5 hardware with per-vCPU PPI virtualization state not present in the v3 file.
- Risks: hard-coded register fan-out for 64/128 PPIs means any architectural expansion must update this code; DVI ordering matters because restore selectively preserves pending state for non-DVI PPIs.
- Study notes: unlike `vgic-v3-sr.c`, this file is almost entirely structured register copy logic. The key concept is DVI-controlled ownership of PPIs between guest and host/hypervisor.

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/Makefile`
- Purpose: build definition for the VHE EL2 KVM hyp objects.
- Important configuration: sets `asflags-y` and `ccflags-y` to `-D__KVM_VHE_HYPERVISOR__`, and suppresses `-Woverride-init` for `switch.o`.
- Object composition: local objects are `timer-sr.o sysreg-sr.o debug-sr.o switch.o tlb.o`; shared parent-directory objects include `vgic-v3-sr.o`, `aarch32.o`, `vgic-v2-cpuif-proxy.o`, `entry.o`, `fpsimd.o`, `hyp-entry.o`, `exception.o`, `vgic-v5-sr.o`.
- Integration role: defines the VHE hyp binary subset and shows that VGIC, exception, FPSIMD, timer, sysreg, and TLB code are all linked into the VHE EL2 image.
- Risks: relative object inclusion means shared code must remain compatible with VHE compile flags; `switch.o` explicitly needs relaxed diagnostics, suggesting initializer patterns that would otherwise warn.
- Study notes: useful as the quickest inventory of the VHE hyp runtime surface.

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/debug-sr.c`
- Purpose: thin VHE wrappers for debug state switching.
- Important symbols: `__debug_switch_to_guest()` and `__debug_switch_to_host()`.
- Dependencies: both delegate to `__debug_switch_to_guest_common()` / `__debug_switch_to_host_common()` from `hyp/debug-sr.h`.
- Integration role: VHE-specific entry points used by the world-switch code in `switch.c`.
- Risks: no local logic; correctness is entirely in the shared common helpers.
- Study notes: this file exists mainly to provide the VHE hyp link targets.

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/switch.c`
- Purpose: main VHE guest run loop and EL2 trap/world-switch control for arm64 KVM.
- Important symbols: `__compute_hcr()` builds the effective `HCR_EL2`, including nested virtualization handling; `__activate_traps()` / `__deactivate_traps()` switch trap state, timers, vectors, and CPTR; `kvm_vcpu_load_vhe()` / `kvm_vcpu_put_vhe()` perform load/put sequencing; `__kvm_vcpu_run_vhe()` is the actual guest enter/exit loop.
- Fast-path trap handling: `kvm_hyp_handle_timer()`, `kvm_hyp_handle_eret()`, `kvm_hyp_handle_tlbi_el2()`, `kvm_hyp_handle_cpacr_el1()`, `kvm_hyp_handle_zcr_el2()` try to resolve selected sysreg traps entirely in EL2. `hyp_exit_handlers[]` maps ESR exception classes to handlers.
- Nested/VHE specifics: `__compute_hcr()` merges guest HCR with host constraints, manages `VNCR_EL2`, and tracks `VCPU_IN_HYP_CONTEXT`. `fixup_guest_exit()` repairs guest-visible PSTATE mode for nested hyp-context runs before generic exit fixup.
- Dependencies: extensive KVM/ARM64 internals including sysreg save/restore, FPSIMD, timers, debug monitors, vectors, nested virtualization helpers, TLBI emulation, and guest exception entry.
- Integration role: central execution engine for VHE systems, tying together sysreg state, stage-2 MMU activation, trap routing, guest entry, exit fixup, and panic recovery.
- Risks: this file sits on multiple architectural fault lines: nested virtualization, VHE/nVHE differences, timer offset semantics, direct EL2 trap emulation, and erratum workarounds. Small ordering bugs around `isb/dsb`, `HCR_EL2.TGE`, or sysreg save/restore would be catastrophic.
- Study notes: trace one run through `kvm_vcpu_load_vhe()` -> `__kvm_vcpu_run_vhe()` -> `fixup_guest_exit()` -> `kvm_vcpu_put_vhe()`. The helper handlers are mostly optimized escape hatches to avoid full host exits.

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/sysreg-sr.c`
- Purpose: VHE system-register save/restore logic for host, guest EL1, and nested guest EL2-visible state.
- Important symbols: `__sysreg_save_vel2_state()` / `__sysreg_restore_vel2_state()` move virtual EL2 state through EL1-compatible register views; `sysreg_save_*_vhe()` and `sysreg_restore_*_vhe()` wrap common state save/restore; `__vcpu_load_switch_sysregs()` / `__vcpu_put_switch_sysregs()` implement load/put-time sysreg switching.
- Nested EL2 handling: when `is_hyp_ctxt(vcpu)` is true, the code saves/restores guest EL2 state using EL1 accesses under VHE, including `SCTLR_EL2`, `TTBR*`, `TCR_EL2`, `TCR2_EL2`, `PIR*`, `POR`, `SP_EL2`, `ELR_EL2`, `SPSR_EL2`, and special `CNTHCTL_EL2` bit preservation.
- Dependencies: shared sysreg helpers from `hyp/sysreg-sr.h`, KVM context feature predicates (`ctxt_has_tcrx`, `ctxt_has_s1pie`, `ctxt_has_sctlr2`), nested virtualization helpers, and MPAM support.
- Integration role: used by the VHE world-switch path to keep the bulk of guest sysreg state off the hot EL2 trap path by loading once at `vcpu_load()` and saving once at `vcpu_put()`.
- Risks: EL1/EL2 register-view translation is subtle, especially in VHE versus non-VHE guest modes. `CNTHCTL_EL2`/`CNTKCTL_EL1` compatibility and feature-conditional save/restore are easy places for silent state skew.
- Study notes: separate “common/user state” from “virtual EL2 state”. The comments explicitly explain why some registers are handled on every guest entry/exit while others are only handled on load/put.

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/timer-sr.c`
- Purpose: minimal VHE timer state helper.
- Important symbol: `__kvm_timer_set_cntvoff()` writes `cntvoff_el2`.
- Integration role: exposes the EL2 timer offset write used elsewhere in the hyp timer code.
- Risks: trivial locally; any bug would be in the callers or architectural assumptions about `CNTVOFF_EL2`.
- Study notes: single-purpose register shim.

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/tlb.c`
- Purpose: VHE EL2 implementations of VMID-scoped TLB invalidation and nested TLBI emulation.
- Important symbols: `enter_vmid_context()` / `exit_vmid_context()` temporarily switch EL2 from host view into the target guest VMID context by loading stage-2, clearing `HCR_TGE`, and applying erratum workarounds; `__kvm_tlb_flush_vmid_*()` provide IPA/range/full flushes; `__kvm_tlbi_s1e2()` emulates trapped guest EL2 stage-1 TLBI ops.
- Dependencies: KVM hyp helpers, `asm/tlbflush.h`, current running VCPU lookup, feature checks for speculative AT errata, and raw TLBI macros like `__tlbi_level()`/`__flush_s2_tlb_range_op()`.
- Integration role: backend called from stage-2 page-table update paths and VHE trap emulation to ensure guest-visible TLB maintenance occurs with the correct VMID and EL1/EL0 target semantics.
- Risks: ordering is critical: the code deliberately sequences `dsb`, TLBI, stage-1 invalidation, sync, and `isb`. Wrong `TGE` handling or missing stage-2 reloads would invalidate the wrong context or miss guest TLBs.
- Study notes: the core idea is that under VHE, normal TLBI instructions target EL2/EL0, so the hypervisor temporarily reconfigures itself to make them hit guest EL1/EL0 instead.

## `sources/bpf-next/arch/arm64/kvm/hyp_trace.c`
- Purpose: host-side setup for non-VHE hypervisor tracing buffers, clock synchronization, event registration, and tracefs control.
- Important symbols: `hyp_clock` delayed-work state estimates mult/shift conversion from counter cycles to boot time; `hyp_trace_load()`/`hyp_trace_unload()` allocate, map/share, and load trace buffers into hyp; `hyp_trace_enable_tracing()`, `hyp_trace_swap_reader_page()`, `hyp_trace_reset()`, `hyp_trace_enable_event()` are `trace_remote_callbacks`.
- Buffer management: allocates a `struct hyp_trace_desc`, backing `simple_buffer_page` arrays for all CPUs, maps them into hyp (`create_hyp_mappings()` or page sharing), and then calls `__tracing_load`/`__tracing_unload` via `kvm_call_hyp_nvhe`.
- Clock handling: `__hyp_clock_work()` periodically compares hyp counter snapshots against kernel boot time, recomputes `mult/shift`, warns if drift exceeds 1us, and pushes calibration into hyp with `__tracing_update_clock`.
- Event plumbing: `hyp_trace_init_events()` assigns stable IDs to `__hyp_events_*` and `__hyp_event_ids_*`; tracefs exposes `write_event` and `trace_clock`.
- Dependencies/config: only active for nVHE-style tracing flows, depends on `trace_remote`, tracefs, simple ring buffer APIs, KVM hyp calls, and `CONFIG_ARM_ARCH_TIMER_OOL_WORKAROUND` constraints.
- Integration role: bridges Linux tracing infrastructure with EL2-resident trace production.
- Risks: page sharing/unsharing must unwind correctly across CPUs/pages on partial failure; clock estimation assumes architected counter behavior and explicitly rejects some timer workarounds.
- Study notes: read as three pieces: hyp clock calibration, shared buffer lifecycle, and tracefs/remote-trace callback registration.

## `sources/bpf-next/arch/arm64/kvm/hyp_trace.h`
- Purpose: tiny feature gate for hyp tracing init.
- Important configuration: `kvm_hyp_trace_init()` is declared only under `CONFIG_NVHE_EL2_TRACING`, otherwise inlined to a no-op returning 0.
- Integration role: lets common init code call tracing setup unconditionally.
- Risks: none locally.
- Study notes: this header documents that the tracing implementation is specifically tied to nVHE EL2 tracing support.

## `sources/bpf-next/arch/arm64/kvm/hypercalls.c`
- Purpose: handles guest SMCCC/PSCI/KVM vendor hypercalls and exposes firmware-register configuration for those features.
- Important symbols: `kvm_smccc_call_handler()` dispatches trapped calls; `kvm_ptp_get_time()` implements KVM PTP hypercall payload; `kvm_smccc_filter_*()` manages per-VM function-range filters via maple tree; `kvm_arm_get_fw_reg()` / `kvm_arm_set_fw_reg()` expose feature/bitmap registers to userspace.
- Feature policy: default allowlist covers SMCCC version, arch features, and PSCI ranges; bitmap-gated features cover TRNG, PV time, KVM vendor calls, and PTP. Filter actions can override with handle/deny/forward-to-user.
- Userspace integration: `kvm_prepare_hypercall_exit()` builds `KVM_EXIT_HYPERCALL`; `kvm_vm_smccc_set_attr()` handles `KVM_ARM_VM_SMCCC_FILTER`; firmware register bitmaps and workaround levels are configurable before first run, with `-EBUSY` after launch.
- Dependencies: SMCCC macros/helpers, PSCI/TRNG backends, maple tree API, KVM feature probing (`kvm_has_feat()`), and spectre mitigation state queries.
- Integration role: this is the control plane for guest-visible firmware services and for VMM policy over which SMCCC functions are handled in-kernel versus denied or forwarded.
- Risks: filter precedence over bitmap policy is deliberate and security-sensitive; reserved architectural SMCCC ranges are forcibly handled to prevent userspace from lying about mitigation state.
- Study notes: the file is split cleanly into runtime call handling and userspace-visible feature/filter configuration. The workaround-level encoding logic matters for ABI compatibility.

## `sources/bpf-next/arch/arm64/kvm/inject_fault.c`
- Purpose: injects synchronous aborts, undefined exceptions, SErrors, and exclusive/atomic faults into guests, including nested virtualization routing.
- Important symbols: `exception_target_el()` selects EL1 vs EL2 delivery for NV guests; `inject_abt64()` / `inject_abt32()` build architecturally appropriate abort state; `kvm_inject_sea()`, `kvm_inject_dabt_excl_atomic()`, `kvm_inject_serror_esr()` are main public entry points.
- Nested behavior: many decisions depend on `vcpu_has_nv()`, `is_nested_ctxt(vcpu)`, `HCR_EL2`, `HCRX_EL2`, `SCTLR2_EL1/EL2`; nested-targeted faults may be delegated with `kvm_inject_nested_*`.
- Architecture details: handles FEAT_DoubleFault2 effects (`EASE`, `NMEA`, `TMEA`), S1PTW-derived fault levels, AArch32 versus AArch64 ESR/FSR formats, and masked/unmasked SError delivery semantics.
- Dependencies: KVM nested helpers, ESR macros, guest sysreg accessors, pending-exception helpers, and fault syndrome helpers.
- Integration role: common backend used by MMIO/MMU/fault paths when KVM needs to synthesize architecturally plausible guest exceptions instead of exiting to userspace.
- Risks: this code encodes subtle routing rules for EL0/EL1/EL2 and nested guests; wrong target EL or ESR format would be guest-visible architectural breakage.
- Study notes: start with `exception_target_el()` and the `*_esr_elx`/`*_far_elx` helpers. Many later decisions reduce to “which EL should observe the injected fault?”

## `sources/bpf-next/arch/arm64/kvm/mmio.c`
- Purpose: MMIO data packing/unpacking plus stage-2 data-abort handling for in-kernel or userspace-emulated MMIO.
- Important symbols: `kvm_mmio_write_buf()` / `kvm_mmio_read_buf()` convert register-sized scalar data to/from byte buffers; `io_mem_abort()` decodes a guest data abort and routes it to in-kernel IO bus emulation or to userspace; `kvm_handle_mmio_return()` completes load emulation on return.
- Behavior: handles invalid-syndrome (`NISV`) exits, special `LD64B/ST64B*` forwarding, read/write decoding from ESR, sign-extension for narrow loads, guest/host endianness conversion via `vcpu_data_guest_to_host()` / `vcpu_data_host_to_guest()`, and PC advance on completion.
- Dependencies: KVM trap decode helpers, KVM IO bus APIs, run-struct exit ABI (`KVM_EXIT_MMIO`, `KVM_EXIT_ARM_NISV`, `KVM_EXIT_ARM_LDST64B`), and tracepoints.
- Integration role: sits between stage-2 abort handling in `mmu.c` and device models/userspace. It is the standard ARM64 MMIO exit/emulation bridge.
- Risks: correctness depends on exact syndrome interpretation, especially sign extension and width handling. Protected-VM invalid-syndrome faults bypass userspace and inject SEA directly.
- Study notes: read `io_mem_abort()` as the main control flow; the buffer helpers are intentionally small and architecture-agnostic.

## `sources/bpf-next/arch/arm64/kvm/mmu.c`
- Purpose: top-level arm64 KVM MMU management: hyp mappings, stage-2 MMU lifecycle, guest abort resolution, memslot/map/unmap/flush/write-protect flows, and host/pKVM sharing utilities.
- Important symbols: `kvm_init_stage2_mmu()` / `kvm_free_stage2_pgd()` / `kvm_uninit_stage2_mmu()` manage stage-2 lifetime; `kvm_handle_guest_abort()` is the main stage-2 fault handler; `user_mem_abort()`, `gmem_abort()`, `pkvm_mem_abort()` resolve different backing types; `create_hyp_mappings()`, `create_hyp_io_mappings()`, `create_hyp_exec_mappings()`, `create_hyp_stack()` manage EL2 mappings.
- Page-table plumbing: `kvm_s2_mm_ops` and `kvm_hyp_mm_ops` bind the generic pgtable engine to host memory alloc/free/cache/TLB routines; `KVM_PGT_FN()` selects normal vs protected implementations.
- Fault flow: `kvm_handle_guest_abort()` validates ESR/FSC, resolves nested shadow stage-2 translations, distinguishes MMIO vs memory, handles access-flag faults, then dispatches to GMem/user/pKVM mapping paths. `kvm_s2_fault_*` helpers encapsulate VMA lookup, PFN pinning, permission derivation, THP/block sizing, and final map/relax operation.
- Memslot/dirty logging: `kvm_mmu_wp_memory_region()`, `kvm_mmu_split_memory_region()`, `kvm_arch_mmu_enable_log_dirty_pt_masked()`, and `kvm_arch_commit_memory_region()` coordinate write-protecting and splitting stage-2 mappings for dirty logging.
- TLB/cache maintenance: uses stage-2 unmap/flush/write-protect helpers, remote TLB flush calls, and cache flushing for non-FWB systems. `kvm_set_way_flush()` / `kvm_toggle_cache()` handle guest set/way cache maintenance policy.
- Hyp-sharing/private VA: tracks shared PFNs with an rbtree for pKVM host<->hyp sharing, and maintains a downward-growing private EL2 VA allocator under `io_map_base`.
- Dependencies: very broad: MMU, page pinning, hugetlb/THP, MTE, pKVM, nested S2, tracepoints, hyp calls, and the generic pgtable API from `pgtable.c`.
- Integration role: this is the orchestrator tying the generic page-table library to the rest of arm64 KVM runtime and host memory management.
- Risks: it mixes concurrency (`mmu_lock`, SRCU, mmap lock, invalidate sequence), host/user memory pinning, nested translation, protected VM policy, and huge-page/block mapping decisions. Subtle races around `mmu_invalidate_seq`, incorrect cacheability decisions, or wrong mapping-size upgrades would be hard to diagnose.
- Study notes: split study into four themes: hyp mapping setup, stage-2 MMU lifecycle, guest-abort resolution, and dirty-logging/memslot maintenance. The `struct kvm_s2_fault_desc` plus `struct kvm_s2_fault_vma_info` helpers are the cleanest entry point into the fault path.
