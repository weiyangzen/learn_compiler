# Chunk Research: chunk_a650ca677576_0002

Source path: `sources/linux/arch/x86/kvm/x86.c`  
Line range: 9626-14571

## Scope

This chunk is the final and largest tail slice of x86 KVM's common implementation file. It begins inside the end of `x86_emulate_instruction()` and then covers instruction emulation wrappers, fast PIO completion, clock/TSC notifiers, vendor module initialization and teardown, paravirtual hypercalls, event injection, APICv inhibition, vCPU entry/run/blocking paths, userspace `KVM_RUN` handling, register/sregister/FPU ioctls, vCPU lifecycle, VM lifecycle, memslot metadata and dirty logging hooks, async page fault delivery, noncoherent DMA tracking, INVPCID emulation, SEV-ES MMIO/PIO helpers, tracepoint exports, and module init/exit.

The chunk depends heavily on declarations and helper definitions in earlier parts of `x86.c`, KVM headers, and vendor backends. It is not a standalone compilation unit because the first visible lines close a function that started before line 9626.

## APIs And Data Surface

Visible exported or externally consumed APIs include:

- Emulation and PIO: `kvm_emulate_instruction()`, `kvm_emulate_instruction_from_buffer()`, and `kvm_fast_pio()`.
- Vendor module lifecycle: `kvm_x86_vendor_init()` and `kvm_x86_vendor_exit()`.
- Feature/capability setup: `kvm_setup_xss_caps()`, plus the private `kvm_setup_efer_caps()` and `kvm_ops_update()`.
- Hypercalls: `____kvm_emulate_hypercall()` and `kvm_emulate_hypercall()`.
- APICv and event helpers: `kvm_apicv_activated()`, `kvm_vcpu_apicv_activated()`, `__kvm_vcpu_update_apicv()`, `kvm_set_or_clear_apicv_inhibit()`, `kvm_inc_or_dec_irq_window_inhibit()`, `kvm_get_nr_pending_nmis()`, and scan-IOAPIC request helpers.
- vCPU run and halt interfaces: `kvm_arch_vcpu_ioctl_run()`, `kvm_vcpu_has_events()`, `kvm_arch_vcpu_runnable()`, `kvm_emulate_halt_noskip()`, `kvm_emulate_halt()`, `handle_fastpath_hlt()`, `kvm_emulate_ap_reset_hold()`, dynamic-yield/preemption helpers, and `kvm_arch_interrupt_allowed()`.
- Register and state ioctls: `kvm_arch_vcpu_ioctl_get_regs()`, `kvm_arch_vcpu_ioctl_set_regs()`, `kvm_arch_vcpu_ioctl_get_sregs()`, `kvm_arch_vcpu_ioctl_get_mpstate()`, `kvm_arch_vcpu_ioctl_set_mpstate()`, `kvm_arch_vcpu_ioctl_set_sregs()`, `kvm_arch_vcpu_ioctl_set_guest_debug()`, `kvm_arch_vcpu_ioctl_translate()`, `kvm_arch_vcpu_ioctl_get_fpu()`, and `kvm_arch_vcpu_ioctl_set_fpu()`.
- vCPU and VM lifecycle: `kvm_arch_vcpu_precreate()`, `kvm_arch_vcpu_create()`, `kvm_arch_vcpu_postcreate()`, `kvm_arch_vcpu_destroy()`, `kvm_vcpu_reset()`, `kvm_vcpu_deliver_sipi_vector()`, virtualization CPU enable/disable hooks, `kvm_arch_init_vm()`, `kvm_arch_free_vm()`, `kvm_arch_pre_destroy_vm()`, and `kvm_arch_destroy_vm()`.
- Memory-region hooks: `__x86_set_memory_region()`, `kvm_arch_free_memslot()`, `memslot_rmap_alloc()`, `kvm_arch_memslots_updated()`, `kvm_arch_prepare_memory_region()`, and `kvm_arch_commit_memory_region()`.
- Miscellaneous architecture hooks: `kvm_arch_vcpu_in_kernel()`, `kvm_arch_vcpu_get_ip()`, `kvm_arch_vcpu_should_kick()`, `kvm_get_linear_rip()`, `kvm_is_linear_rip()`, `kvm_get_rflags()`, `kvm_set_rflags()`, async page fault hooks, noncoherent DMA hooks, guest_memfd hooks when configured, `kvm_spec_ctrl_test_value()`, `kvm_fixup_and_inject_pf_error()`, `kvm_handle_memory_failure()`, `kvm_handle_invpcid()`, `kvm_sev_es_mmio()`, and `kvm_sev_es_string_io()`.

File-scope state and data touched in this chunk include `kvm_x86_ops`, `kvm_caps`, `kvm_host`, `x86_emulator_cache`, `vendor_module_lock`, `kvm_lock`, `vm_list`, per-CPU `cpu_tsc_khz`, cpufreq and pvclock notifier blocks/work items, APICv inhibit masks and counters, vCPU `arch` fields for pending events, MMIO/PIO completion, FPU, debug registers, async PF tracking, and VM `arch` fields for memslots, clocks, PMU, APIC maps, and protected/private memory.

## Control Flow

The opening lines finish the writeback path of `x86_emulate_instruction()`: successful emulation updates interruptibility, retires PMU instruction/branch events, writes RIP/RFLAGS, handles single-step exits, requests event reinjection when IF changes, and records whether emulator registers must later be synced back to the vCPU.

Fast PIO uses small completion state machines. `kvm_fast_pio()` dispatches to input or output helpers. In-kernel PIO completion skips the emulated instruction immediately; userspace PIO records `arch.complete_userspace_io` and `arch.cui_linear_rip`, then `kvm_arch_vcpu_ioctl_run()` resumes by invoking the stored completion callback before entering the guest again. The `OUT 0x7e` quirk preserves old RIP advancement behavior.

Clock and TSC control flow is notifier driven. CPU frequency and hotplug callbacks update per-CPU TSC frequency with synchronous IPIs, request guest clock updates for affected vCPUs, and on x86-64 coordinate pvclock master-clock invalidation through irq_work and workqueue indirection to avoid timekeeper lock deadlocks.

`kvm_x86_vendor_init()` is the vendor-module bring-up path. It serializes with `vendor_module_lock`, validates host FPU/FXSR/PAT/CET assumptions, allocates emulator and MMU resources, seeds `kvm_caps` and `kvm_host`, calls vendor `hardware_setup()`, installs static-call dispatch through `kvm_ops_update()`, verifies all online CPUs, registers timing/perf callbacks, derives VM type and TSC limits, and initializes MSR lists. Error labels unwind only the resources acquired before the point of no return. `kvm_x86_vendor_exit()` unregisters callbacks, tears down LAPIC/MMU/user-return MSRs/emulator cache, flushes Xen static keys, and clears the vendor dispatch entry.

Hypercalls flow through `kvm_emulate_hypercall()`, which delegates to Xen or Hyper-V handlers when enabled, otherwise to `____kvm_emulate_hypercall()`. The common handler masks 32-bit operands, rejects nonzero CPL, switches on KVM hypercall numbers, may kick/yield target vCPUs, may write wallclock/TSC pairing data, may send PV IPIs, and for `KVM_HC_MAP_GPA_RANGE` exits to userspace with `KVM_EXIT_HYPERCALL` plus a completion callback.

Event injection is centered on `kvm_check_and_inject_events()`. It first processes nested events and reinjection state, prioritizes pending exceptions, handles RF/DR7 details, then conditionally injects SMI, NMI, IRQ, or requests immediate entry/exit when windows are busy. `vcpu_enter_guest()` is the main run-loop state machine: it drains `KVM_REQ_*` requests in a carefully ordered sequence, handles exits requested by userspace or hypervisors, accepts APIC events, reloads MMU roots, disables preemption/IRQs, switches SRCU and vCPU mode to `IN_GUEST_MODE`, loads FPU/xfeatures/debug/PKRU/PMU state, calls vendor `vcpu_run()`, unwinds host state after VM-Exit, handles IRQ accounting and profiling, then invokes vendor `handle_exit()`. `vcpu_run()` repeatedly calls `vcpu_enter_guest()` or `vcpu_block()` until an exit to userspace or error is needed.

`kvm_arch_vcpu_ioctl_run()` wraps the vCPU run from userspace. It post-initializes the MMU, loads the vCPU and guest FPU, validates sync-reg bitmaps, syncs dirty userspace state, handles pending userspace I/O completion callbacks, validates pre-run state, enters `vcpu_run()`, then stores requested sync regs, saves run metadata, unlocks SRCU, deactivates signal masks, and puts the vCPU.

Register ioctl helpers are direct marshaling layers with protected-state guards. Setting general registers clears pending exceptions and requests event processing. Setting sregs validates CR0/CR4/EFER/long-mode relationships, updates APIC base, descriptor tables, CRs, EFER, segment registers, PDPTRs where applicable, MMU reset/TLB flush requests, and pending interrupt bitmaps. Guest debug setup may inject DB/BP, updates effective debug registers and DR7, toggles single-step RFLAGS behavior, updates the exception bitmap, and adjusts APICv inhibition for `KVM_GUESTDBG_BLOCKIRQ`.

Lifecycle flow creates vCPUs by initializing MP state, MMU, LAPIC, PIO page, MCE banks, dirty masks, emulator context, guest FPU, async PF hash, PMU, vendor vCPU state, Xen state, CPUID-dependent defaults, TSC frequency, reset state, and MMU. Destruction unwinds async PF, MMU, kvmclock, last-vCPU per-CPU pointers, vendor state, emulator/FPU/PMU/LAPIC/MCE/CPUID resources. VM initialization validates type, initializes page tracking, MMU, vendor VM state, clocks, TSC defaults, APICv, Hyper-V/Xen, PMU settings, and quirk warnings; destruction frees internal memslots, PMU, vCPUs, filters, irqchip, APIC map, MMU, page tracking, Xen/Hyper-V, and vendor VM state.

Memory-region control flow allocates internal slots with `vm_mmap()` and installs them across all address spaces, allocates reverse maps and large-page metadata for new/moved memslots, rejects external page-tracker memslot moves, invalidates MMIO SPTEs on memslot generation changes, updates CPU dirty logging requests, and applies dirty-log flag transitions by recovering huge pages, splitting/write-protecting SPTEs, and flushing remote TLBs.

Async page fault control flow maintains an open-addressed per-vCPU GFN hash. Not-present handling records the GFN and either injects a paravirtual #PF with a token or requests artificial halt. Present handling deletes/broadcasts tokens, writes the page-ready token to guest memory, injects a LAPIC vector if needed, and wakes the vCPU. Dequeue is gated by PV APF state, LAPIC availability, and whether the guest-visible token slot is free.

The SEV-ES tail implements GHCB-backed MMIO and string PIO completion state machines. MMIO first tries in-kernel handling, then exits to userspace for the unhandled fragment and resumes through `complete_sev_es_emulated_mmio()`. String PIO advances `arch.sev_pio_data` and `arch.sev_pio_count` in page-sized batches and stores PIO completion callbacks until all data is transferred.

The file ends by exporting tracepoints and registering module init/exit. `kvm_x86_init()` initializes xstate sizes, MMU module state, and SMT RSB mitigation gating; `kvm_x86_exit()` warns if the no-APIC vCPU static key remains enabled.

## State

This chunk mutates nearly all runtime layers of x86 KVM state:

- vCPU instruction/emulation state: RIP, RFLAGS, register dirty/sync flags, exception queues, interrupt/NMI/SMI state, `complete_userspace_io`, PIO/MMIO fragments, single-step metadata, debug registers, and PMU counters.
- Guest execution state: `vcpu->mode`, SRCU read-side state, FPU/xfeatures/PKRU/debug/PMU host-guest switches, APICv active state, APIC event bitmaps, MP state, halt/AP reset state, async PF halt state, and nested guest-mode requests.
- VM state: APICv inhibit reasons and update locks, APIC map, TSC/kvmclock state, memslot metadata, MMU page budgets, dirty logging state, noncoherent DMA count, PMU and mediated PMU ownership, Hyper-V/Xen per-VM state, private/protected memory mode, and internal memslot mappings.
- Global/module state: vendor dispatch table `kvm_x86_ops`, global capabilities `kvm_caps`, host MSR/capability snapshots in `kvm_host`, emulator cache, cpufreq and pvclock notifiers, perf callbacks, static keys, and tracepoint exports.

Several state transitions are protected by explicit locking or ordering: `vendor_module_lock` for vendor module loading, `kvm_lock` for global VM list notifier walks, SRCU around vCPU/VM memory access, `apicv_update_lock` around APICv inhibit changes, `slots_lock` for internal memslots, IRQ/preemption disabling around guest entry and host-state switches, and memory barriers around guest-mode transitions, APF ready notification, virtualization shutdown, and SRCU unlock/lock boundaries.

## Dependencies

Important in-file and cross-file dependencies visible from this chunk:

- Vendor callbacks through `kvm_x86_call()` and `kvm_x86_ops`, including `hardware_setup`, `hardware_unsetup`, `vcpu_run`, `handle_exit`, `inject_*`, `interrupt_allowed`, nested ops, APICv hooks, register/segment/CR/EFER hooks, guest memory hooks, and SEV/guest_memfd hooks.
- MMU helpers from x86 KVM MMU code: root sync/load/reload, TLB flush, memslot reverse maps, large-page metadata, dirty logging, page tracking, gva-to-gpa translation, page fault injection, and INVPCID/PCID invalidation.
- LAPIC/IOAPIC/PIT/irqchip code for APIC state, EOI exitmaps, posted interrupts, timer switching, interrupt delivery, scan requests, and AP reset/SIPI flows.
- Hyper-V and Xen integrations for alternate hypercalls, SynIC timers, crash/reset exits, TLB flushes, APIC EOI bitmaps, vCPU/VM init/destroy, and pending event injection.
- Linux kernel infrastructure: cpufreq notifiers, CPU hotplug, percpu state, irq_work/workqueues, SRCU, mutex/rwsem/raw spinlocks, perf callbacks, FPU APIs, debug registers, MSR read/write helpers, memory mapping/unmapping, RCU, static keys, module init/exit, and tracepoint export macros.
- UAPI contracts: `struct kvm_run`, `KVM_EXIT_*`, `KVM_HC_*`, `KVM_SYNC_X86_*`, `struct kvm_regs`, `struct kvm_sregs`, `struct kvm_sregs2`, `struct kvm_mp_state`, `struct kvm_fpu`, `struct kvm_translation`, and guest debug controls.
- Compile-time configuration gates: `CONFIG_X86_64`, `CONFIG_CPU_FREQ`, `CONFIG_KVM_SMM`, `CONFIG_KVM_HYPERV`, `CONFIG_KVM_XEN`, `CONFIG_KVM_IOAPIC`, `CONFIG_KVM_GUEST_MEMFD`, `CONFIG_HAVE_KVM_ARCH_GMEM_PREPARE`, `CONFIG_HAVE_KVM_ARCH_GMEM_INVALIDATE`, and `CONFIG_KVM_SW_PROTECTED_VM`.

## Risks

- `vcpu_enter_guest()` has dense ordering requirements. Moving request handling, SRCU transitions, IRQ/preemption disable/enable, `vcpu->mode` updates, posted interrupt sync, FPU/debug/PKRU state switches, or barriers can create lost wakeups, stale TLB/MMIO state, host-state leakage, or missed interrupt delivery.
- Event injection priority is subtle. Incorrectly reordering nested VM-Exit handling, reinjection, pending exceptions, SMI/NMI/IRQ windows, RF updates, or `-EBUSY` immediate-exit handling can violate architectural event ordering or cause event injection loops.
- Userspace I/O completion callbacks rely on `complete_userspace_io`, `pio.count`, MMIO fragment cursors, and linear RIP checks. Bugs can double-advance RIP, complete stale I/O after userspace modified state, corrupt PIO/MMIO data, or leave the vCPU stuck in repeated exits.
- Register and sregister ioctls expose UAPI compatibility constraints. Protected-state checks, obsolete `KVM_MP_STATE_SIPI_RECEIVED` translation, `OUT 0x7e` behavior, `KVM_HC_MAP_GPA_RANGE` return compatibility, and sync-reg bitmaps are externally observable.
- APICv inhibition is concurrency-sensitive. The code kicks vCPUs before toggling global inhibit state and uses read/write semaphores to synchronize per-vCPU APICv updates; weakening this can trip sanity checks or let vCPUs run with inconsistent APIC virtualization state.
- Vendor module initialization has a point-of-no-return boundary. Adding late failure paths without unwinding notifiers, perf callbacks, static calls, MMU state, MSR lists, or emulator cache can leak resources or leave mixed vendor state.
- Memslot and dirty logging paths affect MMU correctness. Incorrect metadata allocation/free, move/delete handling, large-page alignment accounting, write-protection granularity, or TLB flush decisions can produce stale writable mappings or memory tracking bugs.
- FPU/xstate/debug handling must preserve host state. Failure to unload guest FPU before modifying xstate, restore hardware breakpoints, mask synthetic TF from userspace, or clear XFD_ERR can leak guest/host state or break debugging.
- Async PF token/hash management depends on bounded open addressing and guest-visible cached writes. Hash deletion mistakes can make GFNs unfindable, while token-slot races can lose wakeups or block dequeue of ready events.
- SEV-ES helpers assume GHCB scratch/data pointers are not stack objects and that VMGEXIT is trap-like. Violating those assumptions can create use-after-return or RIP advancement bugs.

## Unresolved Cross-Chunk References

- The chunk starts inside `x86_emulate_instruction()`. Its setup, restart path, emulator callbacks, `writeback` variable initialization, and emulation result classification are in the previous chunk.
- Most globals referenced here are declared earlier: `kvm_x86_ops`, `kvm_caps`, `kvm_host`, `x86_emulator_cache`, `vendor_module_lock`, `vm_list`, `kvm_lock`, `cpu_tsc_khz`, feature/module parameters, and many static keys.
- Helper implementations such as `emulator_pio_in/out`, `complete_emulator_pio_in`, `kvm_prepare_emulated_mmio_exit`, `init_emulate_ctxt`, `kvm_skip_emulated_instruction`, `kvm_pmu_*`, `kvm_apic_accept_events`, `kvm_lapic_*`, `kvm_mmu_*`, and `kvm_vcpu_ioctl_x86_{get,set}_vcpu_events` are outside this requested range.
- Vendor-specific behavior is unresolved without SVM/VMX files and `asm/kvm-x86-ops.h`; this chunk documents the common dispatch and ordering but not backend implementations.
- Nested virtualization details are delegated to `kvm_x86_ops.nested_ops` and related VMX/SVM code. The exact semantics of `check_events`, `triple_fault`, `has_events`, and nested state page retrieval are not visible here.
- Hyper-V, Xen, SEV/SEV-ES, guest_memfd, IOAPIC, PIT, MMU, and PMU behavior is only visible through common integration calls; their internal state machines live in sibling KVM files.
- The tracepoints exported near the end are defined in KVM trace headers, not in this chunk.
