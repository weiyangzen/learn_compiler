## `sources/bpf-next/arch/x86/kvm/hyperv.c`
- Purpose: main x86 KVM Hyper-V emulation engine. It implements Hyper-V MSRs, SynIC, synthetic timers, synthetic debugger MSRs, Hyper-V hypercalls, TSC reference page handling, Hyper-V CPUID leaves, eventfd-backed signal events, and nested/direct TLB flush/IPI hypercalls.
- Important symbols/configuration: `synic_*()` manages synthetic interrupt controller state and SINT MSRs; `stimer_*()` manages per-vCPU synthetic timers via `hrtimer`; `kvm_hv_set_msr_common()` / `kvm_hv_get_msr_common()` split partition-wide vs vCPU-local MSRs; `kvm_hv_hypercall()` decodes ABI registers, validates CPUID-gated access, and handles TLB flush/IPI/signal/message/debug/userspace exits; `kvm_hv_setup_tsc_page()` computes and writes Hyper-V TSC page scale/offset from pvclock data; `kvm_get_hv_cpuid()` synthesizes Hyper-V CPUID leaves exposed to guests.
- Dependencies: tightly coupled to LAPIC/IOAPIC/PIC interrupt routing (`lapic.h`, `ioapic.h`, `irq.h`), KVM clock/MMU (`mmu.h`, `get_kvmclock_ns`, nested GPA translation), Xen coexistence (`xen.h` for shared hypercall page behavior), and host kernel services like `hrtimer`, `eventfd`, `idr`, `srcu`, and tracepoints.
- Integration role: this is the bridge between guest-visible Hyper-V ABI and KVM internals. It plugs into MSR emulation, guest exit routing (`KVM_EXIT_HYPERV_*`), IRQ routing updates (`KVM_IRQ_ROUTING_HV_SINT`), APICv inhibition, nested virtualization TLB coordination, and userspace-assisted Hyper-V operations such as posted messages, SynDBG, crash/reset notification, and extended hypercalls.
- Risks: many paths are concurrency-sensitive. SynIC vector bitmaps/APICv inhibition depend on atomic MSR updates and `apicv_update_lock`; TSC page code relies on ordering (`smp_wmb`) and status transitions; nested TLB flush targeting races with L2 migration are tolerated by falling back to broader flush behavior; Hyper-V message delivery can silently degrade into `-EAGAIN`/coalescing semantics; host vs guest write distinctions are security-relevant because host writes bypass guest ABI restrictions in several MSR handlers.
- Study notes: follow the lifecycle in layers: `kvm_hv_vcpu_init()` allocates per-vCPU state, `kvm_hv_set_cpuid()` populates capability cache, `hv_check_msr_access()` and `hv_check_hypercall_access()` gate ABI exposure, then inspect three major fast paths: SynIC interrupt/message delivery, synthetic timer expiration/rearming, and hypercall dispatch for TLB flush/IPI. The sparse VP set helpers are key for understanding Hyper-V’s scalable processor targeting format.

## `sources/bpf-next/arch/x86/kvm/hyperv.h`
- Purpose: public KVM-internal Hyper-V interface for x86. It exposes helper accessors, feature constants, stubs for non-`CONFIG_KVM_HYPERV` builds, and entry points used by the rest of KVM.
- Important symbols/configuration: `to_kvm_hv()`, `to_hv_vcpu()`, `to_hv_synic()`, `to_hv_stimer()` map generic KVM objects to Hyper-V state; `kvm_hv_hypercall_enabled()` checks guest ABI enablement via CPUID plus `hv_guest_os_id`; `kvm_hv_invtsc_suppressed()` captures the subtle invariant-TSC exposure rule tied to `HV_X64_MSR_TSC_INVARIANT_CONTROL`; `kvm_hv_get_tlb_flush_fifo()` and `kvm_hv_nested_transtion_tlb_flush()` support Hyper-V nested TLB flush queues.
- Dependencies: depends on `linux/kvm_host.h`, `x86.h`, and the internal `struct kvm[_vcpu]_hv*` layouts defined elsewhere. Many inline helpers assume the allocation/init contract enforced in `hyperv.c`.
- Integration role: central include for other x86 KVM codepaths that need to ask “is Hyper-V enabled?”, access SynIC/vector state, purge queued Hyper-V TLB flushes, or invoke Hyper-V initialization/teardown/CPUID/MSR/hypercall services.
- Risks: most helpers assume `to_hv_vcpu(vcpu)` may be `NULL`; call sites must respect that. The `hv_stimer_to_vcpu()` container math relies on `stimer->index` being valid and preserved. The non-`CONFIG_KVM_HYPERV` stub section must remain behaviorally safe because generic KVM code includes this header unconditionally.
- Study notes: this header is a good map of Hyper-V feature boundaries: MSR/hypercall core, SynIC/timers, TSC page, CPUID enforcement, eventfd ioctl, and nested TLB flush plumbing.

## `sources/bpf-next/arch/x86/kvm/i8254.c`
- Purpose: emulates the legacy 8253/8254 PIT and speaker port, including programmable channel state, timer scheduling, IRQ reinjection, and userspace state save/restore ioctls.
- Important symbols/configuration: `pit_get_count()` / `pit_get_out()` derive guest-observed counter/output from elapsed host time; `create_pit_timer()` programs the channel 0 `hrtimer` and enforces `min_timer_period_us`; `pit_timer_fn()` queues deferred IRQ injection work; `pit_do_work()` toggles IRQ0 through `kvm_set_irq()` and optionally propagates NMI watchdog behavior; `kvm_pit_set_reinject()` enables ack-tracked reinjection mode and inhibits APICv while active.
- Dependencies: relies on in-kernel irqchip support (`ioapic_in_kernel`, `kvm_set_irq`, irq ack/mask notifiers), `hrtimer`, `kthread_worker`, and KVM PIO bus registration. Channel 0 behavior is tied to IOAPIC/PIC delivery semantics in surrounding KVM IRQ code.
- Integration role: provides the legacy timer device used by guests expecting PIT IRQ0 and PC speaker semantics. It registers PIO devices at `0x40-0x43` and `0x61`, integrates with irq routing, migration helpers, reinjection controls, and KVM ioctls for PIT state snapshotting.
- Risks: timer/reinject logic is deliberately stateful and race-aware. The comments call out APICv/AVIC issues where EOIs may not trap; this is why reinjection disables APICv. Mode emulation is approximate in places (`mode 3` odd-count comment, mode 4 precision FIXME), so timing-sensitive guests may observe edge-case inaccuracies. Periodic timer throttling can change guest-programmed cadence.
- Study notes: channel 0 is the only path that creates host timers/IRQs; channels 1 and 2 are mostly state emulation. Read/write state machines (`RW_STATE_*`) are essential to understanding how byte-oriented PIT programming maps to full 16-bit counts.

## `sources/bpf-next/arch/x86/kvm/i8254.h`
- Purpose: PIT internal definitions and API surface for x86 KVM when `CONFIG_KVM_IOAPIC` is enabled.
- Important symbols/configuration: `struct kvm_kpit_channel_state` stores per-channel counter/latch/mode/gate state; `struct kvm_kpit_state` adds global timer/reinject bookkeeping; `struct kvm_pit` wraps PIO devices, notifiers, worker, and owning `kvm`; constants define PIT ports, frequency, and address span.
- Dependencies: includes `kthread.h`, `kvm/iodev.h`, `uapi/asm/kvm.h`, and `ioapic.h`, reflecting that PIT is both an emulated I/O device and an IRQ source wired into KVM irqchip code.
- Integration role: exposes PIT lifecycle and ioctl helpers to the rest of KVM (`kvm_create_pit`, `kvm_free_pit`, get/set PIT state, reinject control).
- Risks: structure layout matters for userspace state copy helpers and for lock coverage documented in comments. Code outside this header must honor that most of `kvm_kpit_state` is protected by `lock`.
- Study notes: the header makes clear that KVM models PIT as a device plus a worker-driven IRQ source, not just a passive counter state blob.

## `sources/bpf-next/arch/x86/kvm/i8259.c`
- Purpose: emulates the dual 8259 PIC pair, including IRR/IMR/ISR state, priority arbitration, initialization command words, ELCR, polling mode, EOI handling, and PIO registration.
- Important symbols/configuration: `pic_set_irq1()` applies edge/level semantics into IRR; `pic_get_irq()` computes highest-priority deliverable IRQ relative to `priority_add` and ISR nesting; `kvm_pic_read_irq()` performs intack and cascaded slave handling; `pic_ioport_write()` implements ICW/OCW programming and mask updates; `pic_irq_request()` updates the PIC output latch seen by generic IRQ code.
- Dependencies: uses KVM PIO bus, LAPIC acceptance checks, IRQ notifier paths, and `ioapic.h`/`irq.h` definitions. `kvm_notify_acked_irq()` links PIC EOI/ack behavior to assigned devices and routing consumers.
- Integration role: forms the legacy external interrupt source when KVM uses in-kernel irqchip. `irq.c` queries `vpic->output` for pending external interrupts and calls `kvm_pic_read_irq()` to fetch vectors.
- Risks: locking is subtle because `pic_clear_isr()` intentionally drops the PIC lock before notifier callbacks to avoid recursion deadlocks. PIC emulation also contains partial/historical behavior mismatches noted in comments, e.g. virtual wire NMI support and unsupported single/level-sensitive init modes.
- Study notes: understand master/slave cascade on IRQ2 first; most complexity follows from that plus rotating priorities and the distinction between edge-triggered `last_irr` tracking and level-triggered ELCR behavior.

## `sources/bpf-next/arch/x86/kvm/ioapic.c`
- Purpose: in-kernel IOAPIC emulation, including MMIO register model, redirection table programming, IRQ line state tracking, delivery to LAPICs, RTC-specific EOI coalescing, and mask notifier infrastructure.
- Important symbols/configuration: `ioapic_read_indirect()` / `ioapic_write_indirect()` implement IOREGSEL/IOWIN semantics; `ioapic_set_irq()` manages IRR, coalescing, edge-vs-level behavior, and lazy EOI refresh under APICv; `ioapic_service()` translates a redirection entry into `kvm_lapic_irq`; `kvm_ioapic_update_eoi()` clears `remote_irr` and may reinject deferred level interrupts; RTC helpers (`rtc_irq_*`) track guest EOIs manually for IRQ8.
- Dependencies: deeply integrated with LAPIC delivery helpers, irq routing, irqfd resampler/mask notifier paths, workqueues, and KVM MMIO bus registration. It assumes knowledge of APIC delivery modes and KVM’s in-kernel irqchip lifecycle.
- Integration role: primary GSI-to-LAPIC router for full irqchip mode. It backs MMIO accesses at the default IOAPIC base, feeds scan requests for EOI-exitmap calculation, and supports state migration via `kvm_get_ioapic()` / `kvm_set_ioapic()`.
- Risks: several edge cases are explicitly handled because guests rely on them: unmasking a stale level IRQ while the device has already deasserted, APICv hiding EOIs for edge interrupts, RTC drift caused by coalesced IRQ8, and interrupt storms causing delayed reinjection. State updates and notifier callbacks run under a spinlock with deliberate unlock/lock windows around notifier invocation.
- Study notes: focus on the distinction between `irr`, `irr_delivered`, and `remote_irr`. `irr` is pending line state, `remote_irr` gates level-trigger reinjection after guest EOI, and `irr_delivered` helps migration/state export avoid replaying already-delivered edge interrupts.

## `sources/bpf-next/arch/x86/kvm/ioapic.h`
- Purpose: IOAPIC internal declarations, redirection entry layout, RTC tracking state, mask notifier API, and lifecycle prototypes.
- Important symbols/configuration: `union kvm_ioapic_redirect_entry` mirrors hardware redirection bits; `struct rtc_status` tracks which vCPUs currently owe EOI for RTC delivery; `struct kvm_ioapic` holds MMIO device state, IRQ line states, delayed EOI work, `irr_delivered`, and an SRCU-protected mask-notifier list; `ioapic_in_kernel()` aliases full irqchip mode.
- Dependencies: depends on `linux/kvm_host.h`, `kvm/iodev.h`, and `irq.h`; consumers also need KVM IRQ routing and LAPIC destination semantics.
- Integration role: shared contract between IOAPIC emulation and generic IRQ code, especially for notifier registration, EOI updates, IOAPIC state save/restore, and vector scanning.
- Risks: redirection entry bitfield layout is ABI-sensitive to the emulation logic. `mask_notifier_list` has split locking rules: writes under `irq_lock`, reads under `irq_srcu`.
- Study notes: this header is the best compact reference for what persistent state the IOAPIC emulation considers authoritative.

## `sources/bpf-next/arch/x86/kvm/irq.c`
- Purpose: generic x86 KVM IRQ orchestration layer. It arbitrates pending interrupts/timers, bridges routing entries to PIC/IOAPIC/MSI/Hyper-V/Xen backends, maintains default routing, and integrates posted-interrupt bypass.
- Important symbols/configuration: `kvm_cpu_has_extint()` / `kvm_cpu_get_extint()` choose among PIC, Xen, split-irqchip userspace vectors; `kvm_set_msi()` and `kvm_msi_to_lapic_irq()` translate MSI routing into LAPIC delivery; `kvm_set_routing_entry()` installs backend-specific routing callbacks; `kvm_scan_ioapic_irq()` / `kvm_scan_ioapic_routes()` decide which EOIs need interception; `kvm_pi_update_irte()` manages posted-interrupt IRTE programming for irqfd bypass.
- Dependencies: depends on Hyper-V, IOAPIC, LAPIC, Xen, irqfd, and x86 backend hooks (`kvm_x86_call`). It is the hub that all interrupt-controller-specific files plug into.
- Integration role: central dispatcher between generic KVM APIs/ioctls and architecture-specific interrupt delivery machinery. It underpins `KVM_IRQ_LINE`, routing table setup, irqfd bypass, default IOAPIC/PIC routing, and migration of timer ownership.
- Risks: behavior differs substantially between full irqchip, split irqchip, and no irqchip modes. Some comments explicitly note correctness gaps around userspace LAPIC interrupt state and nested virtualization. Posted-interrupt bypass must carefully fall back when an IRQ is not single-destination/postable.
- Study notes: read this file as policy, not device emulation. The actual device models live elsewhere; `irq.c` decides which model gets used and when KVM can optimize delivery.

## `sources/bpf-next/arch/x86/kvm/irq.h`
- Purpose: common x86 KVM IRQ declarations for PIC/full-irqchip builds plus generic irqchip mode helpers.
- Important symbols/configuration: `struct kvm_kpic_state` and `struct kvm_pic` define the legacy PIC state model; `irqchip_full()`, `irqchip_split()`, and `irqchip_in_kernel()` expose memory-ordered reads of `kvm->arch.irqchip_mode`; `SELECT_PIC()` maps GSIs to master/slave PIC.
- Dependencies: includes core KVM and LAPIC headers, and conditionally exposes PIC APIs when `CONFIG_KVM_IOAPIC` is enabled.
- Integration role: shared type/prototype header consumed by PIC, PIT, IOAPIC, generic IRQ code, and other x86 KVM subsystems that need irqchip mode checks or timer migration hooks.
- Risks: the mode helpers rely on the paired `smp_wmb()` when setting `irqchip_mode`; callers must use these helpers instead of reading the field directly if they need ordering guarantees.
- Study notes: this header is mostly glue, but the PIC structs and irqchip mode helpers explain how much x86 KVM behavior is gated on “full”, “split”, or “none” irqchip configuration.

## `sources/bpf-next/arch/x86/kvm/kvm-asm-offsets.c`
- Purpose: emits assembler-visible structure offsets for KVM’s low-level assembly paths.
- Important symbols/configuration: under `CONFIG_KVM_AMD`, exports offsets for `vcpu_svm` fields such as `vcpu.arch.regs`, `current_vmcb`, `spec_ctrl`, `vmcb01`, and nested save-area metadata; under `CONFIG_KVM_INTEL`, exports `vcpu_vmx.spec_ctrl`.
- Dependencies: uses `linux/kbuild.h` macros and includes SVM/VMX headers to access structure definitions.
- Integration role: build-time tooling only. The generated offsets are consumed by assembly code that cannot use C structure accessors directly.
- Risks: any structure layout changes in VMX/SVM code must keep this generator in sync or assembly code will silently break.
- Study notes: small file, but important ABI boundary between C and hand-written assembly.

## `sources/bpf-next/arch/x86/kvm/kvm_cache_regs.h`
- Purpose: inline helpers for KVM’s vCPU register cache, control-register reads, guest-mode tracking, and common GPR accessors.
- Important symbols/configuration: `BUILD_KVM_GPR_ACCESSORS()` generates `kvm_rax_read()`-style helpers; `kvm_register_is_available()/mark_dirty()` operate on `regs_avail`/`regs_dirty`; `kvm_register_test_and_mark_available()` is the noinstr-safe fast-path helper; `kvm_read_cr0_bits()`, `kvm_read_cr4_bits()`, `kvm_read_cr3()` selectively pull from hardware cache depending on guest-owned bits; `enter_guest_mode()` / `leave_guest_mode()` toggle `HF_GUEST_MASK` and handle deferred EOI exitmap reloads.
- Dependencies: depends on `kvm_x86_call(cache_reg)` and architecture-owned register/cache fields in `struct kvm_vcpu_arch`. It also assumes lockdep/task-context semantics for caching assertions.
- Integration role: performance-critical header used across x86 KVM to avoid unnecessary VMCS/VMCB reads and to centralize register access invariants.
- Risks: interrupt-context usage is intentionally restricted because cache state transitions are not atomic; only PMI/NMI guest-exit paths are exempt. Misuse can lead to stale or clobbered register state. The “raw” helpers intentionally bypass mode-width truncation semantics and are easy to misuse.
- Study notes: the key mental model is the two-bit state machine documented in comments: unavailable/in-hardware vs available/in-memory vs dirty needing writeback.

## `sources/bpf-next/arch/x86/kvm/kvm_emulate.h`
- Purpose: shared x86 instruction emulator interface and context definition for KVM.
- Important symbols/configuration: `struct x86_exception` carries fault injection metadata; `struct x86_instruction_info` is the decoder-to-intercept contract; `struct x86_emulate_ops` defines the callback surface for memory, registers, segments, control/debug/MSR access, I/O, intercepts, CPUID, SMM, XCRs, and address validation; `struct operand` and `struct x86_emulate_ctxt` hold decoded instruction state, caches, and lazy GPR shadow copies; return codes like `X86EMUL_PROPAGATE_FAULT`, `X86EMUL_IO_NEEDED`, and `X86EMUL_INTERCEPTED` define emulator control flow.
- Dependencies: includes descriptor definitions and FPU types; nearly every x86 KVM backend must implement some subset of `x86_emulate_ops`.
- Integration role: the core contract between decoder/emulator logic and VMX/SVM/KVM runtime. It is the abstraction layer that lets KVM emulate intercepted instructions against guest architectural state without hard-wiring backend details.
- Risks: this is effectively an internal ABI. Callback semantics are strict, especially around “standard” vs “emulated” memory, fault propagation, and register caching. The context contains compact bitfields and unions that are easy to misuse if code assumes wrong operand type/size/mode.
- Study notes: start with `x86_emulate_ops`, then `x86_emulate_ctxt`, then the tiny inline helpers `reg_read()` / `reg_write()`. Those three pieces explain most caller obligations and emulator behavior.

## `sources/bpf-next/arch/x86/kvm/kvm_onhyperv.c`
- Purpose: Hyper-V-aware optimizations for KVM when KVM itself runs as an L1 hypervisor on Hyper-V, focused on remote TLB flush acceleration.
- Important symbols/configuration: `hv_flush_remote_tlbs_range()` / `hv_flush_remote_tlbs()` call Hyper-V guest-mapping flush hypercalls; `__hv_flush_remote_tlbs_range()` tracks whether all vCPUs share a common valid root TDP and flushes either one common root or all observed roots; `hv_track_root_tdp()` updates per-vCPU and VM-wide tracked roots for that optimization.
- Dependencies: relies on Hyper-V kernel helpers from `<asm/mshyperv.h>`, KVM root-TDP state in `struct kvm_arch` / `struct kvm_vcpu_arch`, and the active x86 backend’s `flush_remote_tlbs` hook.
- Integration role: optional optimization path used when KVM delegates remote guest-mapping invalidation to Hyper-V instead of using KVM’s normal host-side shootdown strategy.
- Risks: correctness depends on conservative handling of root convergence. The code intentionally invalidates the shared-root optimization when vCPUs diverge. Locking around `hv_root_tdp_lock` is critical because roots can change while flushes are being issued.
- Study notes: the performance idea is simple: cache a VM-wide common root TDP when possible so Hyper-V flushes do not need to iterate every vCPU’s root.

## `sources/bpf-next/arch/x86/kvm/kvm_onhyperv.h`
- Purpose: declarations and small helpers for Hyper-V-hosted KVM optimizations, with stubs for non-`CONFIG_HYPERV` builds.
- Important symbols/configuration: prototypes for `hv_flush_remote_tlbs_range()`, `hv_flush_remote_tlbs()`, and `hv_track_root_tdp()`; `hv_get_partition_assist_page()` lazily allocates a shared partition assist page and returns its physical address; non-Hyper-V stubs return `-EOPNOTSUPP` or no-op.
- Dependencies: depends on Hyper-V-specific types such as `struct hv_partition_assist_pg` and on KVM arch fields like `kvm->arch.hv_pa_pg`.
- Integration role: small interface layer consumed by KVM code that wants to use Hyper-V enlightened TLB-flush behavior without directly depending on Hyper-V-only implementation details.
- Risks: `hv_get_partition_assist_page()` allocates lazily without visible synchronization in this header; callers rely on broader allocation/usage discipline. Shared single-page design is explicitly a temporary/compatibility choice, not a richer per-vCPU implementation.
- Study notes: the comments explain the guest/host layering well: this is about satisfying Hyper-V TLFS requirements for L2 direct TLB flush support when KVM is the L1 hypervisor.
