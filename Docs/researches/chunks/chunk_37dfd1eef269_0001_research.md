# Chunk Research: chunk_37dfd1eef269_0001

Source path: `sources/linux/arch/x86/kvm/x86.c`
Line range: 1-9625

## Scope and Role

This chunk is the large front portion of x86 KVM's common architecture implementation. It establishes global x86 KVM capabilities, module parameters, MSR exposure tables, exception injection machinery, control/debug register validation, TSC and pvclock state management, common MSR handlers, device/VM/vCPU ioctl entry points, MSR filtering, MMIO/PIO access helpers, and most of the instruction-emulation bridge from KVM into the x86 emulator.

The range ends inside `x86_emulate_instruction()`, before the final writeback/restart handling and before the later vCPU run loop, event injection loop, VM lifecycle, memory-slot handling, async page fault handling, and module/vendor initialization sections. Vendor-specific operations are abstracted throughout this chunk through `kvm_x86_ops` static calls.

## Visible APIs and Entry Points

- Global exported state includes `kvm_caps`, `kvm_host`, `report_ignored_msrs`, `enable_vmware_backdoor`, `enable_pmu`, `enable_mediated_pmu`, `allow_smaller_maxphyaddr`, `enable_apicv`, `enable_ipiv`, `enable_device_posted_irqs`, `kvm_nr_uret_msrs`, and the `kvm_x86_ops` static-call dispatch table.
- Module parameters visible here include `ignore_msrs`, `report_ignored_msrs`, `min_timer_period_us`, `tsc_tolerance_ppm`, `enable_vmware_backdoor`, `force_emulation_prefix`, `pi_inject_timer`, `enable_pmu`, `eager_page_split`, and `mitigate_smt_rsb`.
- User-return MSR APIs include `kvm_add_user_return_msr`, `kvm_find_user_return_msr`, `kvm_set_user_return_msr`, `kvm_get_user_return_msr`, and notifier cleanup helpers.
- Exception and event APIs include `kvm_spurious_fault`, `kvm_deliver_exception_payload`, `kvm_queue_exception`, `kvm_queue_exception_p`, `kvm_requeue_exception`, `kvm_complete_insn_gp`, `kvm_inject_page_fault`, `kvm_inject_emulated_page_fault`, `kvm_inject_nmi`, `kvm_queue_exception_e`, `kvm_require_cpl`, and `kvm_require_dr`.
- Register/control APIs include `load_pdptrs`, `kvm_post_set_cr0`, `kvm_set_cr0`, `kvm_lmsw`, `__kvm_set_xcr`, `kvm_emulate_xsetbv`, `kvm_post_set_cr4`, `kvm_set_cr4`, `kvm_set_cr3`, `kvm_set_cr8`, `kvm_get_cr8`, `kvm_update_dr7`, `kvm_set_dr`, `kvm_get_dr`, and `kvm_emulate_rdpmc`.
- MSR APIs include `kvm_valid_efer`, `kvm_enable_efer_bits`, `kvm_msr_allowed`, `kvm_msr_write`, `kvm_msr_read`, `__kvm_emulate_msr_read`, `__kvm_emulate_msr_write`, `kvm_emulate_msr_read`, `kvm_emulate_msr_write`, `kvm_emulate_rdmsr`, `kvm_emulate_rdmsr_imm`, `kvm_emulate_wrmsr`, `kvm_emulate_wrmsr_imm`, `kvm_set_msr_common`, and `kvm_get_msr_common`.
- Fast/simple instruction helpers include `kvm_emulate_as_nop`, `kvm_emulate_invd`, `handle_fastpath_invd`, `kvm_handle_invalid_op`, `kvm_emulate_mwait`, `kvm_emulate_monitor`, `handle_fastpath_wrmsr`, and `handle_fastpath_wrmsr_imm`.
- Time APIs include `kvm_scale_tsc`, `kvm_read_l1_tsc`, `kvm_calc_nested_tsc_offset`, `kvm_calc_nested_tsc_multiplier`, `kvm_get_monotonic_and_clockread`, `get_kvmclock_ns`, `kvm_guest_time_update`, and `kvm_get_wall_clock_epoch`.
- TLB, steal-time, and vCPU scheduling APIs include `kvm_service_local_tlb_flush_requests`, `kvm_arch_vcpu_load`, and `kvm_arch_vcpu_put`.
- Device/sys/VM ioctl APIs include `kvm_vm_ioctl_check_extension`, `kvm_arch_dev_ioctl`, `kvm_arch_vcpu_ioctl`, `kvm_arch_vcpu_fault`, `kvm_vm_ioctl_enable_cap`, `kvm_arch_vm_compat_ioctl`, `kvm_arch_pm_notifier`, `kvm_arch_vcpu_unlocked_ioctl`, and `kvm_arch_vm_ioctl`.
- Guest memory and emulator APIs include `translate_nested_gpa`, `kvm_mmu_gva_to_gpa_read`, `kvm_mmu_gva_to_gpa_write`, `kvm_mmu_gva_to_gpa_system`, `kvm_read_guest_virt`, `kvm_write_guest_virt_system`, `handle_ud`, `kvm_set_segment`, `kvm_get_segment`, `kvm_emulate_wbinvd`, `kvm_inject_realmode_interrupt`, `__kvm_prepare_emulation_failure_exit`, `kvm_prepare_emulation_failure_exit`, `kvm_prepare_event_vectoring_exit`, `kvm_prepare_unexpected_reason_exit`, `kvm_skip_emulated_instruction`, `x86_decode_emulated_instruction`, and the opening portion of `x86_emulate_instruction`.

## Core State and Data Structures

- `struct kvm_caps kvm_caps` is the central runtime capability snapshot recomputed by vendor module load. This chunk reads it for TSC scaling, PMU, MCE, VM types, quirks, xsave/xss, bus-lock exit, notify VM-exit, protected memory encryption hooks, and ioctl capability reporting.
- `struct kvm_host_values kvm_host` caches host x86 state such as `xcr0`, `xss`, and architectural capability values used by guest feature validation and state load/store.
- `kvm_x86_ops` is the vendor-dispatch structure. The chunk calls static-call wrappers for CR/MSR operations, vCPU load/put, MMU/TLB hooks, LAPIC/APICv hooks, nested virtualization state, device attributes, memory encryption, and emulator intercept checks.
- MSR exposure state is split into `msrs_to_save`, `emulated_msrs`, and `msr_based_features`, backed by `msrs_to_save_base`, `msrs_to_save_pmu`, `emulated_msrs_all`, and `msr_based_features_all_except_vmx`. `kvm_init_msr_lists()` probes host/vendor support and filters entries before userspace can query the lists.
- User-return MSR state is per-CPU `struct kvm_user_return_msrs`, holding host/current values plus a `user_return_notifier`. It defers restoring usermode-visible host MSRs until return to userspace.
- Exception state lives in `vcpu->arch.exception`, `exception_vmexit`, interrupt/NMI/SMI fields, APF state, and request bits such as `KVM_REQ_EVENT`, `KVM_REQ_NMI`, and `KVM_REQ_TRIPLE_FAULT`.
- Control-register state is kept in cached vCPU registers (`cr0`, `cr3`, `cr4`, `cr8`, `cr2`), MMU roots/PDPTRs, EFER, XCR0, IA32_XSS, PKRU, dynamic CPUID dirty flags, and TLB/MMU request bits.
- TSC/pvclock state spans VM fields such as `tsc_write_lock`, `last_tsc_*`, `cur_tsc_*`, `nr_vcpus_matched_tsc`, `use_master_clock`, `master_kernel_ns`, `master_cycle_now`, `pvclock_sc`, and `kvmclock_offset`, plus vCPU fields such as `virtual_tsc_khz`, multipliers/shifts, `l1_tsc_offset`, `l1_tsc_scaling_ratio`, `last_guest_tsc`, `this_tsc_*`, `tsc_catchup`, and protected-TSC flags.
- Paravirtual state includes KVM clock GPA caches, wall-clock GPA, async page fault MSRs and queues, steal-time `gfn_to_hva_cache`, PV EOI, KVM poll control, Hyper-V, Xen, and LAPIC/APIC state accessed through helper modules.
- Userspace control state includes VM capability toggles for split irqchip, x2APIC API, disabled exits, exception payloads, triple-fault events, userspace MSR exits, bus-lock exit, PMU enablement, max vCPU IDs, notify VM-exit, NX hugepage disabling, APIC bus cycle timing, and MSR filters.
- Emulator state centers on `x86_emulator_cache`, `struct x86_emulate_ctxt`, `emulate_ops`, vCPU MMIO fragments, PIO buffers/counts, `complete_userspace_io`, and cached decode/register state.

## Control Flow

- Module-global setup starts with includes, exported common state, static-call declarations for every `kvm_x86_ops` method, module parameters, stat descriptors, and MSR lists. The actual vendor initialization is outside this chunk, but this region defines the data consumed by it.
- MSR accesses flow through `kvm_do_msr_access()`. The vendor/common getter or setter is called first; unsupported accesses may be allowed for host-initiated zero reads/writes of advertised MSRs, rejected/logged, or ignored according to `ignore_msrs` and `report_ignored_msrs`.
- Guest RDMSR/WRMSR emulation first applies MSR filters via `kvm_msr_allowed()`, then calls the common/vendor handlers. Failures can be converted to userspace exits through `kvm_msr_user_space()` if the VM enabled matching `KVM_CAP_X86_USER_SPACE_MSR` reasons.
- Exception queuing uses `kvm_multiple_exception()` to model double-fault and triple-fault behavior. If the vCPU is in nested guest mode, exceptions can be converted to `exception_vmexit` when L1 intercepts them. Payload-bearing #DB and #PF exceptions are delivered later through `kvm_deliver_exception_payload()`.
- CR0/CR4/CR3 writes validate architectural constraints, guest CPUID, paging mode, PDPTRs, CET/WP rules, PCID rules, and vendor-specific constraints. Successful writes mark register state dirty, reset MMU context, reload/free MMU roots, and request appropriate TLB flushes.
- XCR0 and IA32_XSS handling validates feature dependencies such as FP/SSE/YMM, MPX paired bits, AVX512 full mask, XTILE paired bits, guest-supported XCR0/XSS, and dynamic CPUID dirtying.
- TSC setup computes virtual TSC scale factors and optional hardware scaling ratios. `kvm_synchronize_tsc()` uses `tsc_write_lock` to infer whether vCPUs are synchronized, update VM generation state, update per-vCPU offsets, and trigger masterclock updates.
- pvclock updates use seqcounts plus `tsc_write_lock`: `kvm_start_pvclock_update()` blocks guest entries with `KVM_REQ_MCLOCK_INPROGRESS`, `pvclock_update_vm_gtod_copy()` snapshots host time/TSC state and decides whether the VM can use the master clock, and `kvm_end_pvclock_update()` requests per-vCPU clock updates and clears the in-progress request.
- `kvm_guest_time_update()` builds per-vCPU `pvclock_vcpu_time_info`, optionally catches up unstable guest TSC, writes KVM pvclock, updates Hyper-V TSC page state, and updates Xen pvclock caches when configured.
- `record_steal_time()` refreshes the steal-time cache, handles PV TLB flush notification via the guest `preempted` byte, writes versioned steal-time data, and marks the page dirty. `kvm_steal_time_set_preempted()` marks preempted vCPUs only when the exit is at an instruction boundary.
- vCPU load/put orchestrates host mitigation and scheduling state. Load requests L1TF flushes, handles PMU cleanup, emulates WBINVD consistency for noncoherent DMA, invokes vendor load, optionally issues IBPB on vCPU switch, records host PKRU, applies TSC offset adjustments, handles CPU migration, restarts LAPIC timers, and requests steal-time updates. Put records preemption state, updates Xen/steal-time preempted markers under SRCU, calls vendor put, and records host TSC.
- Device and VM ioctl paths marshal user pointers, validate capability/attribute flags, serialize changes with `kvm->lock`, interact with irqchip/PIT/PIC/IOAPIC setup, manage KVM clock/TSC rate, memory encryption hooks, Hyper-V/Xen controls, PMU filters, and MSR filters.
- vCPU ioctl dispatch loads the vCPU, handles LAPIC, interrupts/NMI/SMI, CPUID, MSR batches, one-reg, debug regs, MCE setup/injection, event state, XSAVE/XCRS, TSC controls, nested state, Hyper-V/Xen vCPU attrs, SREGS2, and memory encryption vCPU operations, then releases the vCPU.
- MSR filtering allocates a replacement `kvm_x86_msr_filter`, validates each range bitmap and flags, swaps it under `kvm->lock` with RCU/SRCU synchronization, frees the old filter, and requests intercept recalculation on all vCPUs.
- Emulator memory access translates GVA to GPA through the current walk MMU, handles APIC/MMIO matches, splits page-crossing accesses, prefers direct guest memory when possible, queues MMIO fragments when in-kernel devices cannot fully satisfy an access, and prepares userspace MMIO exits.
- PIO emulation attempts in-kernel PIO bus access first. If no device handles the first element, it fills `kvm_run->io`, stages data in `vcpu->arch.pio_data`, and exits to userspace; later re-entry completes reads via `complete_emulator_pio_in()`.
- `emulate_ops` binds the x86 emulator to KVM-specific register, segment, CR/DR, MSR, MMIO, PIO, CPUID, halt, WBINVD, intercept, SMM, XCR, canonical-address, and page-validity callbacks.
- The opening portion of `x86_emulate_instruction()` validates whether retry-on-page-fault is legal, asks vendor code whether emulation is allowed, handles decode failures, checks code breakpoints, decodes the instruction unless `EMULTYPE_NO_DECODE`, validates VMware backdoor emulation, handles `EMULTYPE_SKIP`, optionally unprotects page-table GFNs and retries, sets fault GPA context, calls `x86_emulate_insn()`, and then begins dispatching exception/PIO/MMIO/userspace-completion outcomes.

## Dependencies

- Local KVM x86 headers provide the subsystem interfaces: `irq.h`, `ioapic.h`, `mmu.h`, `i8254.h`, `tss.h`, `kvm_cache_regs.h`, `kvm_emulate.h`, `mmu/page_track.h`, `x86.h`, `cpuid.h`, `pmu.h`, `hyperv.h`, `lapic.h`, `xen.h`, and `smm.h`.
- Linux core dependencies include KVM host/user APIs, SRCU, user-return notifiers, module parameters, uaccess, perf, cpufreq, suspend, interrupt, scheduler stats, memory encryption, VM allocation, IRQ bypass, and tracepoints.
- x86 architecture dependencies include MSR/EFER/CR constants, debug registers, descriptor helpers, MCE, FPU/XSTATE/XCR/XFD, PKRU, pvclock, Hyper-V clocks, Intel PT, SGX, virtualization state, TLB flushing, speculative mitigation flags, and CPU bug/feature checks.
- Vendor-specific behavior is delegated through `kvm_x86_ops` and nested ops for CR/MSR validation, vendor MSR implementations, APICv, nested intercept/state, TLB flushing, vCPU run/load/put details, emulation checks, memory encryption, device attributes, and TSC multiplier/offset writes.
- MMU and memory dependencies include `vcpu->arch.mmu`, `walk_mmu`, shadow/TDP flags, root roles, PDPTRs, memslots, gfn-to-hva caches, dirty logging, page-track writes, MMIO bus, PIO bus, and APIC access page special cases.
- Paravirtual dependencies include KVM clock MSRs, async page fault support, steal time, PV EOI, Hyper-V MSRs and TSC page, Xen HVM attributes/runstate/pvclock, and guest CPUID feature gates.
- Userspace ABI dependencies are extensive: `KVM_CHECK_EXTENSION`, KVM device attributes, VM/vCPU ioctls, `kvm_run` exits, MSR filters, one-reg encoding, nested state, XSAVE/XCRS, MCE, LAPIC/irqchip/PIT, Hyper-V/Xen, memory encryption, and KVM clock structs.

## Risks and Invariants

- `kvm_caps` fields are documented as needing recomputation from scratch on vendor load. Default or stale values can leak unsupported capabilities to userspace or guests.
- Host-initiated MSR accesses intentionally bypass some guest fault checks but not all feature existence checks. Mixing host-initiated and guest-initiated paths incorrectly can break migration ABI, guest architectural behavior, or userspace save/restore.
- `ignore_msrs` can convert unsupported MSRs into successful reads/writes. This is useful for compatibility but risky because it can hide missing emulation and change guest-visible fault behavior.
- XSTATE-managed MSRs such as U_CET and PL*_SSP require the guest FPU/XSTATE to be loaded before RDMSR/WRMSR. `__msr_io()` and one-reg paths explicitly load/put guest FPU around those accesses; callers that skip this contract can read or write host state.
- Exception payload timing is subtle. Delivering #DB/#PF payloads before actual injection can corrupt DR6/CR2, but old userspace ABIs without `KVM_CAP_EXCEPTION_PAYLOAD` require a compatibility quirk when saving state.
- Double-fault/triple-fault synthesis depends on correct `pending` versus `injected` state. Nested exception VM-exits use a separate `exception_vmexit`, and conflating that with normal exception state can produce spurious shutdowns or missed L1 intercepts.
- CR0/CR4/CR3 validation carries many coupled invariants: long mode requires PAE, paging requires PE, PCIDE requires long mode and low CR3 bits clear, CET requires CR0.WP, CR0.PG/LME/LMA transitions are restricted, and PAE PDPTR reload failures must fault the write.
- TLB and MMU requests distinguish current-context, guest-wide, and all-ASID flushes. Treating one as a superset when it is not can leave stale shadow roots or stale hardware TLB entries, especially with PCID and TDP exceptions.
- TSC synchronization and masterclock use raw spinlocks, seqcounts, host clocksource mode, per-vCPU generations, and migration-compatible heuristics. Small ordering changes risk backwards guest time or non-monotonic pvclock values across vCPUs.
- `kvm_guest_time_update()` must keep IRQs disabled while pairing host TSC and clock data. Updating pvclock with mismatched CPU/TSC frequency data can expose invalid time to the guest.
- Steal-time updates access guest userspace mappings through cached HVAs and rely on current mm matching the VM mm, memslot generation checks, user access fault handling, and dirty marking. The PV TLB flush byte uses atomic-like xchg semantics and memory-barrier pairing.
- MSR filter replacement depends on RCU/SRCU lifetime: new filters are installed under `kvm->lock`, then `synchronize_srcu()` runs before freeing the old filter. Freeing early would race MSR exits.
- Ioctl capability enabling must happen before vCPU or irqchip creation for several features. The code enforces this with `kvm->lock`; missing those checks would allow inconsistent VM state.
- Several protected guest guards reject register, LAPIC, XSAVE/XCRS, and sync-reg access when guest state is protected. Any new userspace ABI touching private guest state needs matching guards.
- MMIO emulation intentionally treats failed host-user memory access as MMIO for historical ABI reasons, even if a memslot exists. This is behaviorally fragile but compatibility-sensitive.
- `emulator_read_write()` rejects stack buffers for large/write-sensitive accesses because MMIO exits may retain pointers in fragments. Passing stack storage through such paths can become use-after-return or corrupt emulation state.
- Atomic cmpxchg emulation only attempts true userspace atomics for naturally sized, page/cache-line-safe accesses to real memory; otherwise it falls back to write emulation and logs once. This changes atomicity semantics but avoids host #AC and MMIO hazards.
- `x86_emulate_instruction()` combines retry, decode, exception injection, nested intercept checks, MMIO/PIO exits, writeback, and single-step/debug state. Its control flow is one of the highest-risk areas, and this chunk ends before the function completes.

## Unresolved Cross-Chunk References

- The line range ends inside `x86_emulate_instruction()` after the `vcpu->arch.complete_userspace_io` branch begins. The final handling of writeback, MMIO/PIO completion, restart behavior, interruptibility toggling, single-step behavior, and return values is in the next chunk.
- `complete_emulated_mmio()` and `complete_emulated_pio()` are only forward-declared in this chunk; their definitions and how they reconnect userspace exits to emulator writeback appear after line 9625.
- Event injection and vCPU run control are only partially represented. Functions declared near the top, including `update_cr8_intercept()` and `process_nmi()`, are implemented later and are required to complete the interrupt/NMI/SMI story.
- The main guest-entry path (`vcpu_enter_guest()`), runnable/blocking checks, halt emulation, and `KVM_RUN` ioctl body are outside this chunk, though many request bits and completion callbacks prepared here are consumed there.
- Register and special-register save/restore helpers (`store_regs`, `sync_regs`, `__get_sregs2`, `__set_sregs2`, general regs, FPU final load/put bodies) are declared or invoked here but implemented later in the file.
- VM and vCPU lifecycle initialization/destruction, reset, APICv inhibit management, memory-slot metadata allocation, async page fault delivery, noncoherent DMA registration, confidential memory hooks, and module/vendor init/exit are after this range.
- Many helper calls resolve to other KVM x86 files: MMU, PMU, LAPIC, Hyper-V, Xen, SMM, CPUID, and vendor modules. This chunk shows their call sites and state contracts but not their implementation.
- `kvm_init_msr_lists()` is visible, but where it is called during vendor initialization and how vendor modules populate `kvm_caps`, `kvm_host`, and `kvm_x86_ops` is outside the requested range.
