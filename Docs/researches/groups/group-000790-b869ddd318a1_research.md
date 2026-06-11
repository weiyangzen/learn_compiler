## `sources/bpf-next/arch/mips/kernel/unaligned.c`
- Purpose: address error (`ADE`) handler for MIPS that emulates many unaligned load/store instructions in software for normal MIPS, microMIPS, and MIPS16e paths, then advances EPC or signals `SIGBUS`/`SIGSEGV`/`SIGILL`.
- Important symbols/config: `do_ade()`, `emulate_load_store_insn()`, `emulate_load_store_microMIPS()`, `emulate_load_store_MIPS16e()`, debugfs knobs `unaligned_instructions` and `unaligned_action`; behavior is heavily gated by `CONFIG_64BIT`, `CONFIG_EVA`, `CONFIG_MIPS_FP_SUPPORT`, `CONFIG_CPU_HAS_MSA`, `CONFIG_MACH_INGENIC`.
- Dependencies/integration: depends on instruction decode unions from `asm/inst.h`, branch helpers (`compute_return_epc`, `MIPS16e_compute_return_epc`, `mm_isBranchInstr`), access helpers/macros (`LoadW`, `StoreDW`, EVA variants), FPU/MSA emulators, `fixup_exception()`, and signal delivery helpers. `do_ade()` is the architecture exception entrypoint.
- Risks/study notes: semantics differ by ISA mode and config; many opcodes intentionally reject emulation to preserve semantics. Fault rollback restores `cp0_epc` and `$31`, so branch-delay handling is central. Review partial-store TODOs, 32-bit-kernel handling of 64-bit ops, and MSA preemption loops if modifying.

## `sources/bpf-next/arch/mips/kernel/uprobes.c`
- Purpose: MIPS uprobe arch glue for instruction validation, XOL setup/teardown, trap classification, notifier handling, and uretprobe return-address hijacking.
- Important symbols/config: `arch_uprobe_analyze_insn()`, `is_trap_insn()`, `arch_uprobe_pre_xol()`, `arch_uprobe_post_xol()`, `arch_uprobe_exception_notify()`, `arch_uprobe_abort_xol()`, `arch_uretprobe_hijack_return_addr()`. Rejects unaligned probe addresses and compact branches.
- Dependencies/integration: uses MIPS branch helpers (`__insn_has_delay_slot`, `__compute_return_epc_for_insn`), generic uprobes state (`struct uprobe_task`, `xol_vaddr`, `saved_trap_nr`), and die notifiers for `DIE_UPROBE` / `DIE_UPROBE_XOL`.
- Risks/study notes: current implementation explicitly excludes MIPS16/microMIPS and compact branches. Delay-slot instructions require EPC recomputation before XOL; wrong handling would resume at the wrong PC or mis-handle traps.

## `sources/bpf-next/arch/mips/kernel/vdso.c`
- Purpose: initialize MIPS VDSO image page arrays and map VDSO, VVAR, optional GIC user page, and optional FP delay-slot emulation page into new processes.
- Important symbols/config: `init_vdso_image()`, `init_vdso()`, `vdso_base()`, `arch_setup_additional_pages()`, `VDSO_NR_PAGES == __VDSO_PAGES`; ABI variants behind `CONFIG_MIPS32_O32` and `CONFIG_MIPS32_N32`.
- Dependencies/integration: uses `struct mips_vdso_image`, `vdso_install_vvar_mapping()`, `_install_special_mapping()`, `io_remap_pfn_range()`, `mips_gic_present()`, `mips_gic_base`, and `current->thread.abi->vdso`.
- Risks/study notes: cache-color alignment for aliasing D-caches is a key correctness detail. Mapping layout changes affect user ABI and timekeeping. The static `gic_mapping.pages` placeholder plus remap sequence is unusual and worth tracing with surrounding vm code before changes.

## `sources/bpf-next/arch/mips/kernel/vmlinux.lds.S`
- Purpose: linker script for MIPS kernel image layout, segment headers, section ordering, init/exit retention, relocation table space, appended DTB support, and debug/discard rules.
- Important symbols/config: `OUTPUT_ARCH(mips)`, `ENTRY(kernel_entry)`, `PHDRS`, `LINKER_LOAD_ADDRESS`, `_text/_etext/_sdata/_edata/__init_begin/__init_end/_end`, `BSS_FIRST_SECTIONS`; config branches for `CONFIG_BOOT_ELF64`, `CONFIG_RELOCATABLE`, `CONFIG_MIPS_ELF_APPENDED_DTB`, `CONFIG_MIPS_RAW_APPENDED_DTB`, `CONFIG_SMP`.
- Dependencies/integration: includes `asm-generic/vmlinux.lds.h` and MIPS asm offsets/thread info headers; shapes final kernel ELF program headers and memory layout consumed by boot/runtime tooling.
- Risks/study notes: `.bss..swapper_pg_dir` 64K alignment is deliberate; small-data sections and relocation table padding are ABI/tooling-sensitive. Any section move can break boot assumptions, exception tables, or relocs tooling.

## `sources/bpf-next/arch/mips/kernel/vpe-mt.c`
- Purpose: runtime control path for starting/stopping/freeing MIPS MT VPEs/TCs plus sysfs/class/chardev setup for the VPE loader.
- Important symbols/config: `vpe_run()`, `cleanup_tc()`, exported `vpe_alloc()/vpe_start()/vpe_stop()/vpe_free()`, sysfs attrs `kill` and `ntcs`, `vpe_module_init()/exit()`. Uses MT control registers (`VPECONF0_*`, `TCSTATUS_*`, `MVPCONTROL_VPC`).
- Dependencies/integration: builds on abstractions from `asm/vpe.h` and shared state in `vpe.c`; manipulates hardware MT state with `dmt()/dvpe()/evpe()/emt()/settc()` and notifies registered `vpe_notifications`.
- Risks/study notes: many paths depend on interrupt disable + MT/VPE config-state sequencing; incorrect ordering could start an already-active TC or corrupt MT state. `vpe_stop()`/`vpe_free()` assume list contents exist; list handling deserves care.

## `sources/bpf-next/arch/mips/kernel/vpe.c`
- Purpose: VPE loader core that owns VPE/TC objects, ELF image buffering, relocation/loading, symbol discovery, device file operations, and notification hookup.
- Important symbols/config: `struct vpe_control vpecontrol`, `get_vpe()/get_tc()/alloc_vpe()/alloc_tc()`, program memory helpers, ELF relocation handlers (`apply_r_mips_*`), `vpe_elfload()`, `vpe_open()/release()/write()`, exports `vpe_get_shared()` and `vpe_notify()`. `CONFIG_MIPS_VPE_LOADER_MT` gates release-time load/run.
- Dependencies/integration: reuses Linux module-style ELF section layout/relocation ideas, depends on `asm/vpe.h` object types and `vpe_module_init()/exit()` from `vpe-mt.c`, and exposes `/dev/vpe1` via `vpe_fops`.
- Risks/study notes: loader trusts a narrow relocation set and custom `_gp` handling; bugs here affect executable correctness silently. `get_vpe()` matches `VPE_MODULE_MINOR` instead of passed `minor`, so this file effectively assumes a single device. Memory ownership across failed loads merits attention.

## `sources/bpf-next/arch/mips/kernel/watch.c`
- Purpose: save/restore/probe CPU watchpoint registers for thread debug state.
- Important symbols/config: `mips_install_watch_registers()`, `mips_read_watch_registers()`, `mips_clear_watch_registers()`, `mips_probe_watch_registers()`. Limits active install/readback to four watch registers, but probes up to eight.
- Dependencies/integration: uses `current_cpu_data.watch_reg_*`, thread watch state in `task_struct`, and CP0 watch register accessors/hazards.
- Risks/study notes: probing logic depends on reading back writable mask bits and `MIPS_WATCHHI_M` chaining. Release-1 pathological fallback in `mips_read_watch_registers()` is important for debugger semantics.

## `sources/bpf-next/arch/mips/kvm/Kconfig`
- Purpose: Kconfig entrypoints for MIPS virtualization/KVM support.
- Important symbols/config: `VIRTUALIZATION`, `KVM`, and `KVM_MIPS_DEBUG_COP0_COUNTERS`. `KVM` depends on `CPU_SUPPORTS_VZ` and `MIPS_FP_SUPPORT`, and selects generic KVM helpers such as `KVM_COMMON`, `KVM_MMIO`, and `HAVE_KVM_READONLY_MEM`.
- Dependencies/integration: ties MIPS KVM into common `virt/kvm/Kconfig`; debug counters feed `stats.c`.
- Risks/study notes: hard dependency on FP support means no KVM build without host FPU support. `KVM_MIPS_DEBUG_COP0_COUNTERS` is observability-only but can add runtime overhead.

## `sources/bpf-next/arch/mips/kvm/Makefile`
- Purpose: object composition for MIPS KVM build.
- Important symbols/config: includes `virt/kvm/Makefile.kvm`, adds include paths, always builds `mips.o emulate.o entry.o interrupt.o stats.o fpu.o hypcall.o mmu.o vz.o`, conditionally `msa.o` and `loongson_ipi.o`, exports `kvm.o` under `CONFIG_KVM`, and always builds `tlb.o`.
- Dependencies/integration: reveals module boundaries: `tlb.o` lives outside `obj-$(CONFIG_KVM)` because its handlers must exist in host kernel context.
- Risks/study notes: object membership is part of arch bring-up; changing it can alter whether code is built-in vs module-linked and affect low-level exception availability.

## `sources/bpf-next/arch/mips/kvm/emulate.c`
- Purpose: instruction/exception emulation helpers for KVM/MIPS, especially branch EPC computation, guest `CP0_Count/Compare` virtualization, WAIT handling, and MMIO load/store emulation.
- Important symbols/config: `kvm_compute_return_epc()`, `update_pc()`, `kvm_get_badinstr*()`, the large family of count/compare helpers, `kvm_mips_emul_wait()`, `kvm_mips_emulate_store()`, `kvm_mips_emulate_load()`, `kvm_mips_complete_mmio_load()`. Supports partial-word/dword merge ops and some Loongson extended loads/stores.
- Dependencies/integration: uses guest register/coprocessor state in `vcpu->arch`, hrtimers for guest timer interrupts, `kvm_mips_callbacks` for GPA translation and interrupt queueing, and KVM MMIO bus APIs.
- Risks/study notes: timer code is subtle and tries to avoid lost interrupts, drift, and discontinuities under disable/enable/frequency changes. MMIO partial-load/store merge cases are easy to regress; resume-PC handling for branch-delay faults is another high-risk area.

## `sources/bpf-next/arch/mips/kvm/entry.c`
- Purpose: runtime code generator for guest entry, guest exit, exception vectors, and TLB refill handlers using UASM.
- Important symbols/config: scratch-register selection via `kvm_mips_entry_setup()`, builders `kvm_mips_build_vcpu_run()`, `kvm_mips_build_enter_guest()`, `kvm_mips_build_tlb_refill_exception()`, `kvm_mips_build_exception()`, `kvm_mips_build_exit()`, `kvm_mips_build_ret_to_guest()/host()`.
- Dependencies/integration: depends on CPU feature flags (`cpu_has_guestid`, `cpu_has_badinstr`, `cpu_has_htw`, `raw_cpu_has_fpu`, `cpu_has_msa`), UASM emitters, TLB miss setup helpers, and layout of `struct kvm_vcpu_arch` / `struct pt_regs`.
- Risks/study notes: this file hard-codes control-register choreography for EBase, GuestCtl, ASID/GuestID, scratch registers, and aux state save/restore. Offset changes in struct layouts or hazard ordering errors can be catastrophic and architecture-specific.

## `sources/bpf-next/arch/mips/kvm/fpu.S`
- Purpose: assembly save/restore routines for guest FPU register state and FCSR.
- Important symbols/config: `__kvm_save_fpu`, `__kvm_restore_fpu`, `__kvm_restore_fcsr`; `Status.FR` determines whether odd doubles are saved/restored separately.
- Dependencies/integration: relies on `asm-offsets.h` VCPU field offsets, CP0 status access, and is called from higher-level aux-state management in `mips.c`.
- Risks/study notes: comment in `__kvm_restore_fcsr` is critical: notifier code in `mips.c` depends on the exact `ctc1` instruction offset to step over benign FP exceptions.

## `sources/bpf-next/arch/mips/kvm/hypcall.c`
- Purpose: minimal hypercall decode/dispatch for KVM/MIPS.
- Important symbols/config: `kvm_mips_emul_hypcall()` decodes `inst.co_format.code`, only code `0` maps to `EMULATE_HYPERCALL`; `kvm_mips_handle_hypcall()` reads call number from `$v0` and args from `$a0-$a3`; `kvm_mips_hypercall()` currently returns `-KVM_ENOSYS`.
- Dependencies/integration: plugs into guest-exit handling path via `EMULATE_HYPERCALL` / `RESUME_GUEST`.
- Risks/study notes: interface exists but implementation is intentionally stubbed. ABI expansion would need careful numbering and argument/result rules.

## `sources/bpf-next/arch/mips/kvm/interrupt.c`
- Purpose: simple interrupt delivery helpers for queued guest exceptions.
- Important symbols/config: `kvm_mips_deliver_interrupts()` walks `pending_exceptions_clr` then `pending_exceptions`; `kvm_mips_pending_timer()` tests `MIPS_EXC_INT_TIMER`.
- Dependencies/integration: fully delegated to `kvm_mips_callbacks->irq_clear()` / `irq_deliver()` and bit definitions from `interrupt.h`.
- Risks/study notes: ordering matters: clears happen before delivers. Bitfield semantics are owned elsewhere, so this file is a thin policy layer.

## `sources/bpf-next/arch/mips/kvm/interrupt.h`
- Purpose: shared interrupt/exception priority definitions for MIPS KVM.
- Important symbols/config: `MIPS_EXC_*` priority numbers, `MIPS_EXC_MAX`, `C_TI`, exported `kvm_priority_to_irq`, `kvm_irq_to_priority()`, `kvm_mips_pending_timer()`, `kvm_mips_deliver_interrupts()`.
- Dependencies/integration: used across exit handling, IRQ injection, timer detection, and Loongson IPI support.
- Risks/study notes: priorities are logical queueing order, not raw IRQ lines; mismatches with `kvm_priority_to_irq` tables in `mips.c` change guest-visible interrupt routing.

## `sources/bpf-next/arch/mips/kvm/loongson_ipi.c`
- Purpose: MMIO model for Loongson-3 virtual IPI hardware.
- Important symbols/config: register base/offset constants, internal helpers `loongson_vipi_read()/write()`, KVM device ops `kvm_ipi_read()/write()`, initializer `kvm_init_loongson_ipi()`.
- Dependencies/integration: stores per-core state in `struct loongson_kvm_ipi` / `struct ipi_state`, registers four MMIO devices on `KVM_MMIO_BUS`, and injects/deasserts IRQ 6 via `kvm_vcpu_ioctl_interrupt()`.
- Risks/study notes: address decoding uses node bits from `addr >> 44` and core bits from `addr >> 8`; this is highly hardware-specific. Writes directly mutate status/buffer state under a spinlock, so side effects should stay symmetric with the guest device model.

## `sources/bpf-next/arch/mips/kvm/mips.c`
- Purpose: main MIPS KVM arch implementation: VM/VCPU lifecycle, guest run loop, exit dispatch, register ioctls, stats descriptors, aux FPU/MSA state management, and init/teardown.
- Important symbols/config: stats headers/descriptors; `kvm_arch_init_vm()/destroy_vm()`, `kvm_arch_vcpu_create()/destroy()/ioctl_run()`, `__kvm_mips_handle_exit()`, register list/get/set helpers, capability enabling (`KVM_CAP_MIPS_FPU`, `KVM_CAP_MIPS_MSA`), aux-state functions `kvm_own_fpu()/own_msa()/drop_fpu()/lose_fpu()`, init via `kvm_mips_init()`.
- Dependencies/integration: orchestrates `kvm_mips_callbacks`, dynamically generated entry code from `entry.c`, MMU helpers from `mmu.c`, timer helpers from `emulate.c`, tracepoints from `trace.h`, assembly save/restore from `fpu.S`/`msa.S`, and die notifier workaround for FCSR/MSACSR restore exceptions.
- Risks/study notes: this is the central policy file. High-risk areas are exit-code handling, guest/host mode transitions, VCPU mode memory barriers, aux-state ownership flags, and the extensive one-reg ABI. Loongson-specific IRQ map overrides are localized here.

## `sources/bpf-next/arch/mips/kvm/mmu.c`
- Purpose: guest-physical-address page-table management for KVM/MIPS, including allocation, walking, mapping, flushing, dirty logging, aging, and VCPU load/put hooks related to timer migration.
- Important symbols/config: `kvm_pgd_alloc()`, `kvm_mips_flush_gpa_pt()`, `kvm_mips_mkclean_gpa_pt()`, `kvm_arch_mmu_enable_log_dirty_pt_masked()`, `kvm_unmap_gfn_range()`, `kvm_age_gfn()`, `_kvm_mips_map_page_fast()`, `kvm_mips_map_page()`, `kvm_mips_handle_vz_root_tlb_fault()`, `kvm_arch_vcpu_load()/put()`.
- Dependencies/integration: uses generic Linux page-table levels/types, KVM MMU memory cache, `kvm_faultin_pfn()`, KVM dirty logging helpers, and VZ root-TLB invalidation from `tlb.c`.
- Risks/study notes: correctness depends on `mmu_lock` + SRCU + `mmu_invalidate_seq` ordering around PFN fault-in. The fast path mutates young/dirty bits in place; the slow path creates GPA mappings with host PFNs. Page-table freeing logic assumes full-subtree invalidation ranges.

## `sources/bpf-next/arch/mips/kvm/msa.S`
- Purpose: assembly save/restore helpers for MIPS SIMD Architecture state, including full vector state, upper-half restore, and MSACSR restore.
- Important symbols/config: `__kvm_save_msa`, `__kvm_restore_msa`, `__kvm_restore_msa_upper`, `__kvm_restore_msacsr`; `kvm_restore_msa_upper` macro handles 32-bit/64-bit and endian variants.
- Dependencies/integration: tied to VCPU FPR/MSA layout via offsets, and used by aux-state management in `mips.c`.
- Risks/study notes: like FCSR restore, `__kvm_restore_msacsr` has a fixed instruction-offset contract with the die notifier. Upper-half restore is optimized for the case where lower FPU state is already live.

## `sources/bpf-next/arch/mips/kvm/stats.c`
- Purpose: COP0 access-profile string table and dump routine for optional debugging counters.
- Important symbols/config: `kvm_cop0_str[]`, `kvm_mips_dump_stats()`, gated by `CONFIG_KVM_MIPS_DEBUG_COP0_COUNTERS`.
- Dependencies/integration: reads per-vCPU `vcpu->arch.cop0.stat[i][j]`; called from VCPU destroy path in `mips.c`.
- Risks/study notes: low complexity; mainly useful to confirm which COP0 regs a guest exercises. Output format is fixed string-array indexed by register number.

## `sources/bpf-next/arch/mips/kvm/tlb.c`
- Purpose: low-level TLB helpers for guest/root TLB invalidation, guest TLB lookup/save/load, GuestID handling, and Loongson guest TLB clear operations.
- Important symbols/config: exported `GUESTID_*` globals, `kvm_vz_host_tlb_inv()`, `kvm_vz_guest_tlb_lookup()`, `kvm_vz_local_flush_roottlb_all_guests()`, `kvm_vz_local_flush_guesttlb_all()`, `kvm_vz_save_guesttlb()`, `kvm_vz_load_guesttlb()`, Loongson clear helpers.
- Dependencies/integration: directly manipulates root and guest CP0 TLB registers, uses `htw_stop()/start()`, GuestCtl1 RID/ID conventions, current CPU TLB geometry, and is called from MMU/VZ paths.
- Risks/study notes: extremely hardware-sensitive. Root GuestID switching around HTW/TLB operations is central to correctness. Guest TLB lookup reconstructs GPA from EntryLo/PageMask and explicitly ignores XPA split-PFN complications.

## `sources/bpf-next/arch/mips/kvm/trace.h`
- Purpose: tracepoint definitions for MIPS KVM transitions, exits, COP0/HWR accesses, aux-state transitions, ASID/GuestID changes, and guest-mode change snapshots.
- Important symbols/config: event classes `kvm_transition`; events `kvm_enter`, `kvm_reenter`, `kvm_out`, `kvm_exit`, `kvm_hwr`, `kvm_aux`, `kvm_asid_change`, `kvm_guestid_change`, `kvm_guest_mode_change`; reason enums and symbolic printers.
- Dependencies/integration: consumed by `mips.c` and other KVM code through `trace_kvm_*` calls; `kvm_guest_mode_change` uses registration callbacks exported from `mips.c`.
- Risks/study notes: event reason constants are part of observability tooling expectations. `TRACE_INCLUDE_PATH .` / `TRACE_INCLUDE_FILE trace` means file placement/build wiring matters.
