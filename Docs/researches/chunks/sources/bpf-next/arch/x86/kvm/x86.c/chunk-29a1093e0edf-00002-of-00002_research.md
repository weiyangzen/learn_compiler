## `sources/bpf-next/arch/x86/kvm/x86.c` (partial chunk)

**Purpose:** This chunk is the core x86 KVM run-time path for instruction emulation completion, fast PIO/MMIO handoff, guest entry/exit, event injection, hypercall handling, vCPU ioctl state sync, vCPU/VM lifecycle, memslot metadata, async page faults, and SEV-ES string/MMIO I/O. It is the main glue between generic KVM state, x86 emulator state, LAPIC/APICv, MMU, pvclock/TSC handling, and vendor backends exposed through `kvm_x86_call(...)`.

**Important symbols and configuration:**
- Emulation/PIO:
  - `kvm_emulate_instruction()`, `kvm_emulate_instruction_from_buffer()`
  - `kvm_fast_pio()`, `kvm_fast_pio_in/out()`, `complete_fast_pio_*()`
  - `complete_emulated_pio()`, `complete_emulated_mmio()`
  - `kvm_handle_memory_failure()`, `kvm_handle_invpcid()`
- Time/TSC/pvclock:
  - `kvm_timer_init()`, `__kvmclock_cpufreq_notifier()`, `pvclock_gtod_notify()`
  - `kvm_hyperv_tsc_notifier()` under `CONFIG_X86_64`
- Vendor/module setup:
  - `kvm_setup_xss_caps()`, `kvm_setup_efer_caps()`
  - `kvm_x86_vendor_init()`, `kvm_x86_vendor_exit()`
  - `kvm_ops_update()` installs vendor static calls from `struct kvm_x86_init_ops`
- Hypercalls:
  - `____kvm_emulate_hypercall()` dispatches KVM paravirt hypercalls
  - supports `KVM_HC_KICK_CPU`, `KVM_HC_SEND_IPI`, `KVM_HC_SCHED_YIELD`, `KVM_HC_MAP_GPA_RANGE`, and `KVM_HC_CLOCK_PAIRING` on `CONFIG_X86_64`
- Event injection and run loop:
  - `kvm_check_and_inject_events()` is the central priority engine for exceptions, SMI/NMI/IRQ, nested exits, and immediate re-exit
  - `vcpu_enter_guest()`, `vcpu_block()`, `vcpu_run()` are the main execution loop
- State ioctls:
  - `kvm_arch_vcpu_ioctl_run()`
  - `kvm_arch_vcpu_ioctl_get/set_regs()`, `get/set_sregs()`, `get/set_mpstate()`, `set_guest_debug()`, `translate()`, `get/set_fpu()`
- Lifecycle:
  - `kvm_arch_vcpu_precreate/create/postcreate/destroy()`
  - `kvm_vcpu_reset()`, `kvm_arch_init_vm()`, `kvm_arch_destroy_vm()`
- Memory slots:
  - `__x86_set_memory_region()`, `kvm_arch_prepare_memory_region()`, `kvm_arch_commit_memory_region()`
  - `memslot_rmap_alloc()`, `kvm_alloc_memslot_metadata()`
- Async PF / protected guest / SEV-ES:
  - `kvm_arch_async_page_not_present/present()`
  - `kvm_sev_es_mmio()`, `kvm_sev_es_string_io()`
- Relevant compile-time gates in visible code:
  - `CONFIG_X86_64`, `CONFIG_CPU_FREQ`, `CONFIG_PREEMPT_RT`, `CONFIG_KVM_SMM`, `CONFIG_KVM_HYPERV`, `CONFIG_KVM_IOAPIC`, `CONFIG_KVM_GUEST_MEMFD`, `CONFIG_KVM_SW_PROTECTED_VM`, `CONFIG_KVM_GENERIC_MEMORY_ATTRIBUTES`

**Dependencies visible in the chunk:**
- Heavy reliance on vendor hooks via `kvm_x86_call(...)` and nested hooks via `kvm_x86_ops.nested_ops`
- Tight coupling to LAPIC/APICv (`kvm_lapic_*`, `kvm_apic_*`, `kvm_ioapic_*`)
- MMU/TLB machinery (`kvm_mmu_*`, `kvm_vcpu_flush_tlb_*`, memslot metadata/rmaps)
- PMU/perf (`kvm_pmu_*`, mediated PMU creation)
- pvclock/cpufreq/timekeeping notifiers
- Userspace ABI through `struct kvm_run` exits: MMIO, hypercall, shutdown, HLT, Hyper-V, IRQ window, IOAPIC EOI, etc.

**Integration role:**
- This is the x86 KVM control plane for “run one vCPU”: requests are serviced, events are prioritized, guest state is loaded, vendor `vcpu_run()` executes, exits are postprocessed, and state is synced back to userspace.
- It also owns much of the ABI boundary behavior:
  - when KVM exits to userspace versus completing in-kernel
  - how partial PIO/MMIO is resumed via `complete_userspace_io`
  - how register/sregs sync interacts with emulation and protected guest state
- VM/vCPU creation and memslot preparation here establish the metadata that the MMU and interrupt subsystems consume later.

**Risks and tricky areas:**
- Event ordering is subtle. `kvm_check_and_inject_events()` documents that asynchronous events can be injected on restarted instructions in some VM-exit cases; the code calls this a real virtualization hole, though usually benign.
- Many flows depend on `complete_userspace_io`; bad userspace sequencing or partial I/O state can strand emulation.
- Fast PIO completion is RIP-sensitive via `cui_linear_rip`; if RIP changed unexpectedly, KVM falls back conservatively.
- APICv inhibit toggling is concurrency-heavy and depends on VM-wide kick/wait ordering to avoid stale guest-entry assumptions.
- Protected guest state paths deliberately hide/deny register access; ioctl callers must tolerate `-EINVAL`.
- `kvm_x86_vendor_init()` is a point-of-no-return setup path with extensive hardware assumptions: FPU/FXSR, PAT[0]=WB, CET supervisor shadow stack disabled, CPU compatibility across online CPUs.
- Memslot dirty logging transitions deliberately force TLB behavior and may split huge pages; correctness depends on MMU/SPTE semantics, not just slot flags.
- Async PF uses per-vCPU hashed token tracking; collisions are handled by linear probing, so corruption or missed deletes would be hard to debug.
- Task switch emulation explicitly bails out for CET-related cases and for MMIO during task switch, returning internal error to userspace.

**Study notes:**
- Read this chunk as layers:
  1. `complete_*` helpers for emulation resumption.
  2. Hypercall/event injection logic.
  3. `vcpu_enter_guest()` and `vcpu_run()` as the main loop.
  4. ioctl state marshaling (`regs`, `sregs`, `mpstate`, `fpu`).
  5. lifecycle/reset/init and memslot management.
- `kvm_x86_call(...)` boundaries are the key abstraction seams; understanding any behavior usually requires pairing this file with the vendor backend implementation.
- The comments around event injection, cpufreq/TSC ordering, APICv inhibit transitions, and dirty logging are high-value; they explain why the code is structured this defensively.
- For ABI study, trace writes to `vcpu->run->exit_reason` and `vcpu->arch.complete_userspace_io`.
- For execution-path study, start from `kvm_arch_vcpu_ioctl_run()` -> `vcpu_run()` -> `vcpu_enter_guest()` -> vendor `vcpu_run()` -> `handle_exit()`.
