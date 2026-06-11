## `sources/bpf-next/arch/x86/kernel/nmi.c`
- Purpose: core x86 NMI dispatch/entry code. It multiplexes NMI types (`NMI_LOCAL`, `NMI_UNKNOWN`, `NMI_SERR`, `NMI_IO_CHECK`), tracks per-CPU stats, handles nested/back-to-back NMIs, and integrates crash/panic paths.
- Important symbols/config: `struct nmi_desc`, `struct nmi_stats`, `nmi_handle()`, `default_do_nmi()`, `exc_nmi`, `set_emergency_nmi_handler()`, `ignore_nmis`, `unknown_nmi_panic`, `panic_on_unrecovered_nmi`, `panic_on_io_nmi`, `nmi_longest_ns`. `CONFIG_NMI_CHECK_CPU`, `CONFIG_X86_FRED`, `CONFIG_KVM_INTEL`, `CONFIG_X86_32` materially change behavior.
- Dependencies/integration: hooks into tracepoints (`trace/events/nmi.h`), RCU list traversal for handler chains, microcode NMI handlers, SEV-ES entry/exit handling, `irqentry_nmi_enter/exit`, crash IPI callback path from reboot/panic code, and platform NMI reason port access via `x86_platform.get_nmi_reason()`.
- Risks: highly concurrency-sensitive. The back-to-back/swallow logic intentionally trades correctness of “real unknown NMI” reporting for dropped-edge mitigation; nested NMI state machine (`NMI_NOT_RUNNING/EXECUTING/LATCHED`) and CR2/DR7 preservation are easy regression points. Emergency handler visibility relies on `smp_wmb()`.
- Study notes: follow the flow `exc_nmi -> default_do_nmi -> nmi_handle`. The FRED path is much simpler because CR2/DR6 stack semantics and NMI unblocking differ from legacy IDT entry.

## `sources/bpf-next/arch/x86/kernel/nmi_selftest.c`
- Purpose: boot-time self-test for NMI IPI delivery, covering remote and local APIC-sent NMI vectors.
- Important symbols/config: `nmi_selftest()`, `test_nmi_ipi()`, `test_nmi_ipi_callback()`, `nmi_unk_cb()`, `nmi_fail`, `nmi_ipi_mask`. Success/failure is encoded with `SUCCESS/FAILURE/TIMEOUT`.
- Dependencies/integration: registers temporary handlers via `register_nmi_handler()` on `NMI_LOCAL` and `NMI_UNKNOWN`, sends IPIs using `__apic_send_IPI_mask(..., NMI_VECTOR)`, and uses cpumask mutation as the completion signal.
- Risks: timeout-based polling (`udelay(1)` up to 1 second) is simplistic; if handler unregister happens after timeout, diagnosis is limited. The unknown-NMI handler intentionally absorbs stray NMIs during testing.
- Study notes: useful as an executable example of NMI handler registration ordering (`NMI_FLAG_FIRST`) and APIC NMI delivery expectations.

## `sources/bpf-next/arch/x86/kernel/paravirt-spinlocks.c`
- Purpose: isolates paravirtual spinlock glue in an ftrace-compatible TU and exposes native lock/unlock/preemption callbacks for paravirt patching.
- Important symbols/config: `virt_spin_lock_key`, `native_pv_lock_init()`, `__native_queued_spin_unlock`, `__native_vcpu_is_preempted`, `paravirt_set_cap()`, `pv_ops_lock`. `CONFIG_SMP` and `CONFIG_PARAVIRT_SPINLOCKS` gate most logic.
- Dependencies/integration: uses static keys for hypervisor detection, `PV_CALLEE_SAVE_REGS_THUNK` wrappers for ABI/calling-convention compatibility, and updates x86 feature caps (`X86_FEATURE_PVUNLOCK`, `X86_FEATURE_VCPUPREEMPT`) based on whether pv ops remain native.
- Risks: correctness depends on function pointer identity comparisons against thunk symbols, so thunk generation and call ABI are part of the contract.
- Study notes: this file is mostly about paravirt patchability and symbol shape, not lock algorithm implementation.

## `sources/bpf-next/arch/x86/kernel/paravirt.c`
- Purpose: defines the default “bare hardware” paravirtual ops table and minimal native assembly helpers used when no hypervisor overrides exist.
- Important symbols/config: `pv_info`, `pv_ops`, `default_banner()`, `paravirt_ret0`, `_paravirt_ident_64`, `pv_native_*` helpers. `CONFIG_PARAVIRT_XXL` controls most CPU/MMU/IRQ op exposure.
- Dependencies/integration: exports the paravirt patch template consumed by x86 paravirt call sites; wraps native CR/MSR/descriptor/TLB operations in function-pointer-friendly form, including callee-save annotations for patching.
- Risks: this is ABI-heavy: op signatures, section placement (`.entry.text`, `.noinstr.text`), and callee-save wrappers must match paravirt patch machinery exactly.
- Study notes: read as the default vtable for x86 paravirt; actual hypervisors replace selected function pointers rather than redefining every caller.

## `sources/bpf-next/arch/x86/kernel/pci-dma.c`
- Purpose: early x86 PCI DMA/IOMMU setup, including SWIOTLB enablement, Xen DMA path, boot parameter parsing, and a VIA DAC quirk.
- Important symbols/config: global `dma_ops`, `panic_on_overflow`, `force_iommu`, `iommu_merge`, `no_iommu`, `iommu_detected`, `x86_swiotlb_enable`; init paths `pci_iommu_alloc()`, `pci_iommu_init()`, `iommu_setup()`. `CONFIG_SWIOTLB`, `CONFIG_SWIOTLB_XEN`, `CONFIG_IOMMU_DEBUG`, `CONFIG_PCI` alter behavior.
- Dependencies/integration: consults CC/SEV memory-encryption attributes, AMD and Intel IOMMU detection, GART init, Xen SWIOTLB remap, and `x86_init.iommu.iommu_init()`. Boot arg `iommu=` is parsed via `early_param`.
- Risks: option parsing is order-sensitive and mutates multiple globals; enabling bounce buffering for encrypted guests is mandatory for correctness. `dma_ops` can be replaced early by Xen-specific ops.
- Study notes: key split is allocation-time detection (`pci_iommu_alloc`) versus later activation/reporting (`pci_iommu_init`).

## `sources/bpf-next/arch/x86/kernel/pcspeaker.c`
- Purpose: trivial init hook that creates the legacy `pcspkr` platform device.
- Important symbols/config: `add_pcspkr()` and `device_initcall(add_pcspkr)`.
- Dependencies/integration: relies on a separate `pcspkr` driver probing a platform device named `"pcspkr"`.
- Risks: none in this TU beyond init ordering and driver/device name coupling.
- Study notes: pure registration shim; no speaker I/O here.

## `sources/bpf-next/arch/x86/kernel/perf_regs.c`
- Purpose: maps x86 `pt_regs`/XMM state into perf’s register-sampling ABI and validates requested register masks.
- Important symbols/config: `pt_regs_offset[]`, `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, `perf_get_regs_user()`. Behavior diverges heavily between `CONFIG_X86_32` and `CONFIG_X86_64`.
- Dependencies/integration: ties perf sample register indices to `struct pt_regs` layout, `struct x86_perf_regs` container layout, `user_64bit_mode()`, and NMI context detection.
- Risks: register index ABI must remain stable. The 64-bit NMI path is defensive because `task_pt_regs()` may be mid-setup; it can return `ABI_NONE` rather than sampling corrupted user state.
- Study notes: the per-CPU `nmi_user_regs` copy on x86_64 is the key special-case to understand for perf-in-NMI correctness.

## `sources/bpf-next/arch/x86/kernel/platform-quirks.c`
- Purpose: initializes generic legacy-platform feature flags based on `hardware_subarch`.
- Important symbols/config: `x86_early_init_platform_quirks()`, `x86_pnpbios_disabled()`, `arch_pnpbios_disabled()`, and fields under `x86_platform.legacy`.
- Dependencies/integration: consumes `boot_params.hdr.hardware_subarch`, updates global x86 platform policy before later device/resource setup, and optionally calls `x86_platform.set_legacy_features()`.
- Risks: global defaults here affect RTC, i8042, warm reset, BIOS region reservation, and PNPBIOS behavior system-wide.
- Study notes: this is policy selection, not probing; subarch decides whether legacy devices are assumed present.

## `sources/bpf-next/arch/x86/kernel/pmem.c`
- Purpose: triggers autoload/registration of the legacy E820 persistent-memory platform device when persistent-memory IO resources exist.
- Important symbols/config: `register_e820_pmem()`, helper `found()`, and `device_initcall`.
- Dependencies/integration: scans iomem resources via `walk_iomem_res_desc(IORES_DESC_PERSISTENT_MEMORY_LEGACY, ...)`, then creates platform device `"e820_pmem"` expected by `drivers/nvdimm/e820.c`.
- Risks: intentionally shallow detection; this file does not validate regions beyond existence.
- Study notes: it is a probe trigger, not the pmem implementation.

## `sources/bpf-next/arch/x86/kernel/probe_roms.c`
- Purpose: discovers BIOS/system/video/adapter ROM regions, registers them as resources, and exposes mapping helpers for PCI option ROM access.
- Important symbols/config: static resources `system_rom_resource`, `extension_rom_resource`, `adapter_rom_resources[]`, `video_rom_resource`; helpers `find_oprom()`, `pci_map_biosrom()`, `pci_biosrom_size()`, `probe_roms()`.
- Dependencies/integration: parses ROM signatures/checksums directly from ISA memory space (`isa_bus_to_virt`), uses PCI driver ID tables for option ROM matching, and registers regions in `iomem_resource`.
- Risks: legacy memory probing is fault-prone, hence extensive `get_kernel_nofault` use. Matching assumes ROM PCI data structures are readable and minimally sane.
- Study notes: the ROM scan order matters: video ROM, system ROM, extension ROM, then adapter ROMs on 2 KiB boundaries.

## `sources/bpf-next/arch/x86/kernel/process.c`
- Purpose: shared x86 process/thread lifecycle and context-switch support: task duplication, fork frame setup, idle selection, speculation/TSC/CPUID controls, I/O bitmap updates, CPU stop path, and `arch_prctl` dispatch.
- Important symbols/config: `arch_dup_task_struct()`, `copy_thread()`, `ret_from_fork()`, `flush_thread()`, `disable_TSC()/enable_TSC()`, `set_cpuid_mode()`, `arch_setup_new_exec()`, `native_tss_update_io_bitmap()`, `__switch_to_xtra()`, `select_idle_routine()`, `stop_this_cpu()`, `arch_prctl`. Large config surface: `CONFIG_X86_IOPL_IOPERM`, `CONFIG_SMP`, `CONFIG_X86_64`, `CONFIG_XEN`, `CONFIG_ADDRESS_MASKING`, `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST_IDLE`.
- Dependencies/integration: touches FPU/shadow-stack/PKRU state, thread flags, CR4 toggling, SPEC_CTRL/AMD SSBD MSRs, TLS/FSGS saved by arch-specific files, idle static call `x86_idle`, APIC shutdown, and user ABI syscalls/prctls.
- Risks: context-switch side effects are scattered across TIF bits; speculation mitigation code is MSR- and topology-sensitive, especially AMD shared-core SSBD state. `copy_thread()` must keep fork ABI, kernel-thread ABI, and user-thread ABI distinct.
- Study notes: split mentally into thread creation, per-thread permission toggles, context-switch extras, and idle/reboot-stop mechanics.

## `sources/bpf-next/arch/x86/kernel/process.h`
- Purpose: small shared header for extra context-switch work.
- Important symbols/config: declaration of `__switch_to_xtra()` and inline `switch_to_extra()`.
- Dependencies/integration: reads thread flags and static branch `switch_to_cond_stibp`; avoids calling the slow path unless `_TIF_WORK_CTXSW_*` bits require it.
- Risks: this inline is performance-critical and encodes the optimization that ignores pure `TIF_SPEC_IB` differences when conditional STIBP is off.
- Study notes: this is the fast-path gate in front of the heavier logic in `process.c`.

## `sources/bpf-next/arch/x86/kernel/process_32.c`
- Purpose: 32-bit-specific task switch, register dump, and user-thread start code.
- Important symbols/config: `__show_regs()`, `release_thread()`, `start_thread()`, `__switch_to()`.
- Dependencies/integration: saves/restores `%gs`, loads TLS descriptors, updates SYSENTER state and `cpu_current_top_of_stack`, switches FPU and resctrl state, and calls shared `switch_to_extra()`.
- Risks: 32-bit segment handling is fragile by nature; comments explicitly avoid transient bad TLS/segment states around NMI/hypervisor exposure.
- Study notes: compare against `process_64.c` to isolate what remains architecture-unique on i386: `%gs` handling, vm86 interactions, and SYSENTER refresh.

## `sources/bpf-next/arch/x86/kernel/process_64.c`
- Purpose: 64-bit-specific task switch, FS/GS base management, PKRU handling, personality transitions, compat thread start helpers, and `do_arch_prctl_64()`.
- Important symbols/config: `save_fsgs()`, `current_save_fsgs()`, `x86_fsgsbase_load()`, `x86_fsbase/gsbase_{read,write}_task`, `start_thread_common()`, `__switch_to()`, `set_personality_64bit()`, `set_personality_ia32()`, `do_arch_prctl_64()`. `CONFIG_COMPAT`, `CONFIG_CHECKPOINT_RESTORE`, `CONFIG_ADDRESS_MASKING`, `CONFIG_X86_X32_ABI`, `CONFIG_IA32_EMULATION` gate many ABI paths.
- Dependencies/integration: depends on FSGSBASE availability, FRED/Xen GS semantics, PKRU hardware state, vdso images, shadow-stack prctl, LAM/MM context flags, and TLS/LDT descriptors.
- Risks: FS/GS selector/base semantics are subtle on non-FSGSBASE and on CPUs with `X86_BUG_NULL_SEG`; prctl paths must preserve ptrace/user ABI expectations. `__switch_to()` is hot and tightly ordered.
- Study notes: the most important split is selector-based TLS versus base-based 64-bit TLS, and how Linux preserves both across context switches and ptrace/prctl updates.

## `sources/bpf-next/arch/x86/kernel/ptrace.c`
- Purpose: x86 ptrace/regset implementation for native, ia32-compat, and x32 tasks, including debug register virtualization and regset/core-dump views.
- Important symbols/config: `regs_query_register_offset/name()`, `putreg()/getreg()`, `ptrace_{get,set}_debugreg()`, `ptrace_write_dr7()`, `arch_ptrace()`, compat helpers `putreg32()/getreg32()`, `task_user_regset_view()`, regset tables `x86_{32,64}_regsets[]`, `update_regset_xstate_info()`.
- Dependencies/integration: ties into perf hardware breakpoints (`register_user_hw_breakpoint`), FPU/xstate regset helpers, FS/GS base accessors from `process_64.c`, TLS helpers, signal delivery (`send_sigtrap`), and generic ptrace/regset infrastructure.
- Risks: ABI complexity is high. Segment register writes have architecture-specific validation; compat ptrace intentionally couples FS/GS selector writes with inferred base updates. The comment on `PTRACE_GETREGSET/PTRACE_SETREGSET` documents existing API ambiguity.
- Study notes: separate three layers: generic reg access, debug-register emulation via perf breakpoints, and regset view selection based on task bitness.

## `sources/bpf-next/arch/x86/kernel/pvclock.c`
- Purpose: common paravirtual clock readout code for KVM/Xen-style pvclock sources, including watchdog touch logic and vsyscall time-info plumbing.
- Important symbols/config: `pvclock_set_flags()`, `pvclock_tsc_khz()`, `pvclock_touch_watchdogs()`, `pvclock_resume()`, `pvclock_read_flags()`, `pvclock_clocksource_read()`, `pvclock_clocksource_read_nowd()`, `pvclock_read_wallclock()`, `pvclock_set/get_pvti_cpu0_va()`.
- Dependencies/integration: relies on pvclock versioned read protocol, ordered TSC reads, watchdog subsystems, VDSO/vclock state, and a global monotonicity clamp via `last_value`.
- Risks: monotonicity correction trades exactness for “never go backwards” on unstable TSC pvclock sources. `PVCLOCK_GUEST_STOPPED` handling mutates shared flags and triggers watchdog resets.
- Study notes: `__pvclock_clocksource_read()` is the core: stable-TSC fast path, otherwise atomic global floor.

## `sources/bpf-next/arch/x86/kernel/quirks.c`
- Purpose: platform and chipset workarounds spanning IRQ balancing, HPET force-enable/restore, NUMA node correction, scrub-control errata, RAS capability quirks, and Apple-machine detection.
- Important symbols/config: many PCI fixup callbacks, `force_hpet_address`, `force_hpet_resume()`, `quirk_amd_nb_node()`, `amd_disable_seq_and_redirect_scrub()`, `early_platform_quirks()`, exported `x86_apple_machine`. Large `CONFIG_*` surface around PCI/HPET/NUMA/SMP.
- Dependencies/integration: driven almost entirely by PCI fixup macros and DMI, and feeds global HPET/IRQ/NUMA/MCE policy used elsewhere.
- Risks: many quirks write undocumented chipset registers. Several are guarded by `hpet_force_user`, but not all. Resume handling depends on cached device/base state remaining valid.
- Study notes: read this as a catalog of one-off hardware policy overrides; the HPET block is the densest and most stateful part.

## `sources/bpf-next/arch/x86/kernel/reboot.c`
- Purpose: x86 reboot/poweroff/halt/shutdown implementation, including reboot-method selection, DMI quirks, emergency restart sequencing, machine ops, and NMI-based CPU shootdown for crash/reboot.
- Important symbols/config: `machine_real_restart()`, `native_machine_emergency_restart()`, `native_machine_shutdown()`, `machine_ops`, `nmi_shootdown_cpus()`, `run_crash_ipi_callback()`, `crash_nmi_callback()`, reboot DMI table and setters (`set_acpi_reboot`, `set_bios_reboot`, `set_efi_reboot`, `set_pci_reboot`, `set_kbd_reboot`).
- Dependencies/integration: uses ACPI/EFI/tboot/PIC/APIC/HPET/IOMMU shutdown paths, real-mode trampoline code, KVM virtualization emergency disable, panic/crash NMI handler injection via `set_emergency_nmi_handler()`, and SMP stop callbacks.
- Risks: emergency paths run with minimal assumptions and cannot safely take normal locks; NMI shootdown is explicitly one-shot. Reboot-method fallback ordering is policy-critical and DMI overrides can change it globally.
- Study notes: there are two intertwined concerns here: selecting a reset mechanism, and forcibly quiescing the machine enough that the mechanism works.

## `sources/bpf-next/arch/x86/kernel/reboot_fixups_32.c`
- Purpose: 32-bit board/chipset-specific reboot fixups invoked before generic reboot methods.
- Important symbols/config: `mach_reboot_fixups()`, fixup callbacks for `cs5530a`, `cs5536`, `rdc321x`, `ce4100`, and the `fixups_table[]`.
- Dependencies/integration: probes PCI devices and performs direct config/MSR/port writes intended to trigger immediate reset.
- Risks: these are hardware-specific escape hatches and assume direct PCI access is safe; the code bails out in interrupt context to avoid unsafe PCI probing.
- Study notes: this file is only consulted from reboot flow; if a fixup succeeds, control is expected not to return.

## `sources/bpf-next/arch/x86/kernel/relocate_kernel_32.S`
- Purpose: 32-bit kexec relocation stub that copies/swaps pages into place and optionally preserves execution context for kexec jump.
- Important symbols/config: `relocate_kernel`, `identity_mapped`, `virtual_mapped`, `swap_pages`, control-page data layout (`ESP`, `CR0`, `CR3`, `CR4`, `CP_*` macros). The code must remain PIC and return with a plain `ret`.
- Dependencies/integration: depends on `struct kimage` page-list encoding (`destination`, `indirection`, `done`, `source` bits), trampoline/control pages, and caller-provided `cpu_has_pae` / `preserve_context`.
- Risks: extremely ABI-sensitive assembly. It disables paging protections, rebuilds stack/state manually, and self-relocates; any layout mismatch with the C-side control page contract is fatal.
- Study notes: understand the two phases: switch to identity mapping and copy pages, then either jump into the new kernel or restore old context after a kexec jump return.

## `sources/bpf-next/arch/x86/kernel/relocate_kernel_64.S`
- Purpose: 64-bit kexec relocation/control stub with support for context preservation, cache incoherency handling, and built-in serial/debug exception helpers.
- Important symbols/config: `relocate_kernel`, `identity_mapped`, `virtual_mapped`, `swap_pages`; saved globals `saved_rsp/saved_cr*`, `kexec_pa_*`, `kexec_debug_*`; debug helpers `pr_char_*`, `kexec_debug_exc_vectors`, `exc_handler`. Flags use `RELOC_KERNEL_*`.
- Dependencies/integration: relies on copied `.text..relocate_kernel`/`.data..relocate_kernel` sections in the control page, identity-mapped page tables, optional TDX/MCE/LA57 handling, and a specific indirection page encoding shared with kexec core.
- Risks: mixes paging/CR/GDT/IDT/CET/LASS manipulation with optional return-to-old-kernel semantics. The debug exception path is bespoke and only minimally recovers from `INT3`.
- Study notes: compared with the 32-bit stub, this version carries much more machine-state normalization and optional debug instrumentation.

## `sources/bpf-next/arch/x86/kernel/resource.c`
- Purpose: trims candidate resource allocations against BIOS ROM space and optionally all E820 regions.
- Important symbols/config: `resource_clip()`, `remove_e820_regions()`, `arch_remove_reservations()`, and global `pci_use_e820`.
- Dependencies/integration: used during x86 resource allocation to avoid assigning memory that overlaps BIOS or E820-described regions.
- Risks: the clipping policy keeps whichever side of the conflict is larger, so callers see a single shrunken range rather than a split resource.
- Study notes: this is small but policy-significant for PCI/resource allocators on x86.

## `sources/bpf-next/arch/x86/kernel/rethook.c`
- Purpose: x86 rethook trampoline implementation that hijacks return addresses, synthesizes `pt_regs`, runs generic rethook handlers, and restores the original return target.
- Important symbols/config: assembly symbol `arch_rethook_trampoline`, C helpers `arch_rethook_trampoline_callback()`, `arch_rethook_fixup_return()`, `arch_rethook_prepare()`. `NOKPROBE_SYMBOL` and stack-frame annotations are important to tooling.
- Dependencies/integration: depends on kprobes register-save macros, `rethook_trampoline_handler()`, unwinder expectations, and kernel segment constants.
- Risks: stack layout is part of the ABI between the assembly trampoline and C callback. The code deliberately creates a non-standard frame; unwinder annotations are required for tooling sanity.
- Study notes: the key trick is replacing the live return address with the trampoline, then letting the generic handler rewrite the saved frame back to the real target.

## `sources/bpf-next/arch/x86/kernel/rtc.c`
- Purpose: x86 RTC/CMOS accessors, persistent clock bridge, and fallback `rtc_cmos` platform-device registration.
- Important symbols/config: `rtc_lock`, `mach_set_cmos_time()`, `mach_get_cmos_time()`, `rtc_cmos_read()/write()`, `update_persistent_clock64()`, `read_persistent_clock64()`, `add_rtc_cmos()`. On `CONFIG_X86_32`, exported `cmos_lock` supports NMI-safe CMOS access protocol.
- Dependencies/integration: delegates actual RTC reads/writes to MC146818 helpers, respects pm-trace RTC abuse, and consults `x86_platform.legacy.rtc` before registering fallback device resources.
- Risks: CMOS access ordering and locking matter, especially on 32-bit NMI paths. Invalid RTC values are handled conservatively by zeroing the returned timespec or erroring the write.
- Study notes: most platform-specific behavior is abstracted behind `x86_platform.{get,set}_wallclock`.

## `sources/bpf-next/arch/x86/kernel/setup.c`
- Purpose: the main x86 `setup_arch()` implementation plus related early-boot helpers for boot params, memblock reservations, initrd relocation, EFI/setup-data parsing, crashkernel reservation, kernel resource registration, and early platform bring-up.
- Important symbols/config: global `boot_params`, `boot_cpu_data`, `_brk_start/_brk_end`, sysctl table, `extend_brk()`, `parse_boot_params()`, `parse_setup_data()`, `early_reserve_memory()`, `reserve_initrd()`, `setup_kernel_resources()`, `x86_configure_nx()`, `setup_arch()`. Many config gates: EFI, IMA, KEXEC_HANDOVER, INITRD, DMI, OHCI1394 DMA, BIOS corruption checks, KASAN, VT, etc.
- Dependencies/integration: orchestrates nearly every early x86 subsystem: E820, memblock, EFI, ACPI, APIC, hypervisor detection, ROM probing, paging/KASLR, crashkernel, real-mode trampoline reservation, NUMA/SMP setup, vsyscall, MCE, console/resource registration, and panic-time kernel-offset dumping.
- Risks: ordering is the whole file. Many helpers exist specifically because a reservation/probe must happen before memblock is opened up, before EFI exits boot services, before page tables stabilize, or before a later subsystem consumes the data.
- Study notes: the best way to read it is as a staged pipeline: early reservations and boot-parameter ingestion, memory-map finalization, page-table/memblock setup, then platform/CPU/device initialization.
