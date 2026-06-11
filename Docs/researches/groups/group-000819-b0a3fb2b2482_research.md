## `sources/bpf-next/arch/powerpc/kernel/eeh_cache.c`
- Purpose: maintains an interrupt-safe PCI address-to-`eeh_dev` cache for EEH, using an `rb_root` of `struct pci_io_addr_range` keyed by `[addr_lo, addr_hi]`.
- Important symbols: `eeh_addr_cache_get_dev()` does locked lookup; `eeh_addr_cache_insert_dev()`/`eeh_addr_cache_rmv_dev()` populate/remove BAR and ROM ranges; `eeh_addr_cache_show()` exposes contents through debugfs.
- Configuration/dependencies: depends on PCI resource helpers, `pci_dev_to_eeh_dev()`, EEH device state (`edev->pe`), rbtree, spinlocks, and debugfs (`DEFINE_SHOW_ATTRIBUTE`, `debugfs_create_file_unsafe`).
- Integration role: only caches devices with EEH enabled, so recovery code can map an MMIO/PIO address back to the affected EEH device quickly from interrupt context.
- Risks: overlapping ranges only emit `pr_warn()` and reuse an existing node; removal restarts full-tree scans and is intentionally expensive; insertion allocates with `GFP_ATOMIC` under the spinlock; the public lookup API takes `unsigned long` while stored bounds are `resource_size_t`.
- Study notes: BAR filtering ignores non-IO/non-MEM resources and sentinel values (`0`, `~0`); the tree is range-partitioned rather than exact-keyed.

## `sources/bpf-next/arch/powerpc/kernel/eeh_driver.c`
- Purpose: main EEH recovery state machine for powerpc PCI devices and PE trees, including driver callbacks, reset sequencing, device removal, hotplug re-add, and permanent failure handling.
- Important symbols: result lattice helpers `eeh_result_priority()`/`pci_ers_merge_result()`; driver ref helpers `eeh_pcid_get()`/`eeh_pcid_put()`; reporting callbacks `eeh_report_error/mmio_enabled/reset/resume/failure`; orchestration in `eeh_reset_device()`, `eeh_handle_normal_event()`, `eeh_handle_special_event()`, and `eeh_pe_reset_and_recover()`.
- Configuration/dependencies: wired to PCI error recovery (`struct pci_driver::err_handler`), PCI hotplug, SR-IOV (`CONFIG_PCI_IOV`), EEH platform ops (`eeh_ops`), PE traversal helpers, and PCI rescan/remove locking.
- Integration role: bridges platform-level PE isolation/reset/unfreeze with Linux PCI driver recovery protocol, including IRQ quiescing, config save/restore, VF teardown/recreation, and user-visible hotplug events.
- Risks: recovery mixes long-lived global locking with sleeps (`ssleep(5)`) and hotplug churn; `eeh_enable_irq()` contains an explicit workaround for unbalanced IRQ state; device identity may change during callback processing (`edev->pdev != pdev` warning); behavior branches heavily on driver EEH-awareness and passed-through/VF PE types.
- Study notes: “actionable” means device exists, is not permanently failed/removed, and PE is not “passed”; PHB errors are forced toward reset; repeated freezes are rate-limited via `freeze_count`/timestamp and eventually permanently disable the PE.

## `sources/bpf-next/arch/powerpc/kernel/eeh_event.c`
- Purpose: moves EEH detection out of interrupt/exception context into a dedicated kernel thread (`eehd`) that serially processes queued EEH events.
- Important symbols: global queue state `eeh_eventlist`, `eeh_event_handler()`, `eeh_event_init()`, `__eeh_send_failure_event()`, `eeh_send_failure_event()`, and `eeh_remove_event()`.
- Configuration/dependencies: uses `kthread_run`, spinlock-protected list operations, completions, `CONFIG_STACKTRACE` stack capture, and the higher-level handlers `eeh_handle_normal_event()` / `eeh_handle_special_event()`.
- Integration role: `__eeh_send_failure_event()` marks a PE `EEH_PE_RECOVERING` before enqueueing, which protects PE lifetime while the event sits pending.
- Risks: single-threaded dispatch can serialize many failures; dropped allocation in interrupt context means recovery is skipped; `eeh_remove_event()` has subtle `force` semantics and skips isolated PE events unless forced to avoid losing meaningful failures.
- Study notes: `eeh_debugfs_no_recover` is a hard drop switch; events with `pe == NULL` mean “special” platform-wide error handling rather than a single PE.

## `sources/bpf-next/arch/powerpc/kernel/eeh_pe.c`
- Purpose: owns the EEH PE hierarchy, PE/device membership, PE state transitions, wait/retry logic, BAR restoration, and PE-to-bus/location lookup.
- Important symbols: allocation/setup via `eeh_set_pe_aux_size()`, `eeh_pe_alloc()`, `eeh_phb_pe_create()`; traversal/search via `eeh_pe_next()`, `eeh_pe_traverse()`, `eeh_pe_dev_traverse()`, `eeh_pe_get()`; topology mutation via `eeh_pe_tree_insert()`/`eeh_pe_tree_remove()`; state helpers `eeh_pe_state_mark()`, `eeh_pe_mark_isolated()`, `eeh_pe_state_clear()`, `eeh_pe_dev_mode_mark()`.
- Configuration/dependencies: depends on `eeh_ops` for PE state/config access, PCI/OF device-tree helpers, and saved `edev->config_space` layout for bridge/device BAR restore.
- Integration role: this is the shared EEH topology/state layer used by recovery, event handling, config restore, sysfs/debug, and bus/location reporting.
- Risks: PE deletion is deferred with `EEH_PE_INVALID` while recovery is in progress, so tree mutation rules are subtle; `eeh_wait_state()` clamps firmware-provided waits but still trusts retry semantics; `eeh_pe_bus_get_nolock()` is only safe when caller already controls PCI topology access; BAR restore logic is ABI-sensitive and uses raw config dword indexes and byte-swapping macros.
- Study notes: PHB PEs are root nodes in `eeh_phb_pe`; passed-through PEs can be excluded from state clears; bridge restore explicitly re-enables memory/master and checks PCIe link readiness.

## `sources/bpf-next/arch/powerpc/kernel/eeh_sysfs.c`
- Purpose: exports EEH device/PE state through sysfs and provides a limited manual recovery hook.
- Important symbols: macro-generated read-only attributes `eeh_mode` and `eeh_pe_config_addr`; `eeh_pe_state_show()`/`eeh_pe_state_store()`; optional `eeh_notify_resume` attribute under `CONFIG_PCI_IOV && CONFIG_PPC_PSERIES`; entry points `eeh_sysfs_add_device()` / `eeh_sysfs_remove_device()`.
- Configuration/dependencies: uses `pci_dev_to_eeh_dev()`, `eeh_ops->get_state()`, `eeh_unfreeze_pe()`, OF property checks (`ibm,is-open-sriov-pf`), and `pci_get_pdn()` for resume-notify state.
- Integration role: gives userspace visibility into per-device EEH metadata and lets a frozen PE be unfrozen by writing the `eeh_pe_state` file.
- Risks: `eeh_pe_state_store()` ignores input content and simply attempts unfreeze if the PE is isolated; file creation errors are only aggregated numerically and may leave partial sysfs state behind; removal must tolerate already-removed parent kobjects.
- Study notes: `EEH_DEV_SYSFS` is used as a local “installed” bit; resume notification support is only added for selected SR-IOV PF/VF topologies.

## `sources/bpf-next/arch/powerpc/kernel/entry_32.S`
- Purpose: 32-bit PowerPC low-level syscall/exception entry, return, and special exception-level unwind paths.
- Important symbols: `prepare_transfer_to_handler`, `transfer_to_syscall`, `ret_from_syscall`, `fast_exception_return`, `interrupt_return`, `ret_from_fork`, `ret_from_kernel_user_thread`, `start_kernel_thread`, plus BookE return paths `ret_from_crit_exc`, `ret_from_debug_exc`, `ret_from_mcheck_exc`.
- Configuration/dependencies: heavily gated by `CONFIG_PPC_BOOK3S_32`, `CONFIG_PPC_E500`, `CONFIG_PPC_KUEP`, `CONFIG_BOOKE`, `CONFIG_44x`, `CONFIG_PPC_47x`; depends on stack-frame/PT-regs offsets and SPR conventions.
- Integration role: establishes the ABI-critical save/restore sequence around `system_call_exception`, `syscall_exit_prepare`, interrupt exit helpers, KUEP segment protection, and `rfi`-based return to user/kernel.
- Risks: correctness depends on exact ordering around SRR0/SRR1 writes and `rfi`; comments call out page-size placement constraints and delicate stack-marker clearing for unwinders; BookE return code must restore extra xSRR/MMU state correctly.
- Study notes: fast/slow syscall exit is selected by `syscall_exit_prepare`; PPC_47x optionally flushes icache on exit; kernel interrupt return includes special handling for emulated stack-store-with-update sequences.

## `sources/bpf-next/arch/powerpc/kernel/epapr_hcalls.S`
- Purpose: provides patchable ePAPR hypercall entry stubs, including an idle hypercall loop on non-`CONFIG_PPC64`.
- Important symbols: `epapr_ev_idle`, `epapr_ev_idle_start`, and exported `epapr_hypercall_start`.
- Configuration/dependencies: uses `EV_HCALL_TOKEN(EV_IDLE)`, thread-local flags (`_TLF_NAPPING`), and is designed to be rewritten by runtime text patching from `epapr_paravirt.c`.
- Integration role: before patching, the stubs return `-1`; after patching, they become the architecture’s concrete hypercall instruction sequences and optional idle call path.
- Risks: correctness depends on the instruction footprint matching the patcher’s expectations; the idle path deliberately loops to tolerate spurious hypervisor wakeups and only exits via exception handling that notices `_TLF_NAPPING`.
- Study notes: the placeholder body is exactly a few instructions plus `blr`, which makes it suitable for DT-provided instruction replacement.

## `sources/bpf-next/arch/powerpc/kernel/epapr_paravirt.c`
- Purpose: enables ePAPR paravirtualization by scanning the flat device tree early and patching in platform-provided hypercall instructions.
- Important symbols: globals `epapr_paravirt_enabled` and `epapr_has_idle`; `early_init_dt_scan_epapr()`, `epapr_paravirt_early_init()`, and `epapr_idle_init()`.
- Configuration/dependencies: depends on flat DT properties `hcall-instructions` and `has-idle`, text patching via `patch_instruction()`, and optional idle stub symbols on 32-bit / Book3E-64 builds.
- Integration role: patches both `epapr_hypercall_start` and, where supported, `epapr_ev_idle_start`; later `postcore_initcall()` installs `epapr_ev_idle` as `ppc_md.power_save`.
- Risks: only accepts up to four instructions and requires 4-byte alignment/length; scan callback returns `-1` on malformed property but the outer init function does not surface richer diagnostics here; idle support is compile-time restricted.
- Study notes: this is very early boot plumbing, so it uses flat-DT accessors rather than full OF device objects.

## `sources/bpf-next/arch/powerpc/kernel/exceptions-64e.S`
- Purpose: implements 64-bit Book3E exception vectors, common save/restore machinery, masked-interrupt replay, special-level exception nesting, and early boot TLB setup.
- Important symbols: `special_reg_save`, `ret_from_level_except`, `ret_from_crit_except`, `ret_from_mc_except`; macro families `EXCEPTION_PROLOG`, `EXCEPTION_COMMON`, `MASKABLE_EXCEPTION`; vector table at `interrupt_base_book3e`; boot/TLB entry points `initial_tlb_book3e`, `start_initialization_book3e`, `book3e_secondary_core_init`, `__setup_base_ivors`.
- Configuration/dependencies: depends on PACA layouts, BookE/Book3E SPRs, KVM hooks (`DO_KVM`), MMU/TLB hardware, feature fixups, watchdog/doorbell/Altivec config, and numerous C handlers (`do_IRQ`, `do_page_fault`, `program_check_exception`, etc.).
- Integration role: this is the architecture boundary for trap entry/exit, interrupt masking behavior, and initial MMU state establishment before higher-level kernel code runs.
- Risks: the code is highly macro-compressed and position-sensitive; special exception nesting relies on explicitly saving/restoring SRR/SPRG/MAS state; the A2 TLB init block has a documented “no branches between labels” constraint because firmware/SCOM can copy the instruction stream raw; bad-stack trampolines and restart-table logic are fragile by design.
- Study notes: `CHECK_NAPPING()` rewrites return NIP for idle wakeups; maskable interrupts can be deferred without full handling when soft-masked; TLB setup handles both classic and HES/A2-style flows.

## `sources/bpf-next/arch/powerpc/kernel/exceptions-64s.S`
- Purpose: the main 64-bit Book3S server exception subsystem, covering real/virtual fixed vectors, syscall/SCV entry, KVM guest interception, soft-masked interrupt replay, machine-check/NMI paths, and several security-mitigation trampolines.
- Important symbols: fixed-section layout macros (`EXC_REAL_BEGIN`, `EXC_VIRT_BEGIN`, `TRAMP_*`), interrupt-definition machinery (`INT_DEFINE_*`, `GEN_INT_ENTRY`, `GEN_COMMON`), `KVMTEST`, `MASKED_INTERRUPT`, `system_call_vectored`, `system_reset_common`, `machine_check_early_common`, `hardware_interrupt_common`, plus flush/mitigation trampolines like `entry_flush_fallback`, `rfi_flush_fallback`, `rfscv_flush_fallback`.
- Configuration/dependencies: deeply tied to PACA state, KUAP/KUEP-like protection helpers, MMU mode feature sections (hash vs radix), KVM Book3S, relocatable-kernel constraints, POWER-specific facilities (CFAR, PPR, TM, HSRR, HMI, HV doorbells), and many C handlers.
- Integration role: defines the ABI-critical entry/exit contract for almost all 64-bit Book3S traps and interrupts, including dual real/virt vector copies and special host-vs-guest routing.
- Risks: placement and reachability constraints are explicit and strict; early-boot endian fixup is extremely delicate; many paths save fewer registers for performance, so correctness depends on async/sync distinction; soft-mask replay and PACA `*_VALID` bookkeeping must match exact SRR/HSRR return paths; speculation/L1D flush fallback code is security-sensitive and stateful.
- Study notes: `scv` is treated specially and marked as soft-masked text; system reset and machine check have bespoke emergency-stack/real-mode handling; async interrupts often skip CFAR/NVGPR save for speed, while KVM/HV-capable variants selectively retain more state.
