## `sources/bpf-next/arch/powerpc/kvm/book3s_xics.c`
- Purpose: implements the in-kernel KVM Book3S XICS interrupt controller, split into ICS source state and ICP per-vCPU presenter state, plus the guest hypercall surface (`H_XIRR`, `H_CPPR`, `H_EOI`, `H_IPI`, `H_IPOLL`).
- Important symbols: `ics_deliver_irq()` updates per-source `pq_state`; `icp_try_update()` is the core atomic ICP state transition helper; `icp_deliver_irq()` handles delivery, rejection, resend bookkeeping, and masked-pending behavior; `icp_down_cppr()` folds CPPR lowering, resend, and synthetic IPI handling.
- Device/config role: `kvm_xics_ops` exposes the KVM device, `xics_set_source()/xics_get_source()` implement source migration/state ioctls, `kvmppc_xics_[gs]et_icp()` serialize ICP register state, and `kvmppc_xics_connect_vcpu()` attaches per-vCPU ICP presenters.
- Dependencies: relies on `book3s_xics.h` data structures, KVM PPC helpers (`kvmppc_book3s_queue_irqprio`, `kvm_notify_acked_irq`, `kvmppc_fast_vcpu_kick`), PowerPC hcall numbers from `asm/hvcall.h`, and Linux debugfs/seq_file for runtime inspection.
- Concurrency model: ICS state uses `arch_spin_lock` plus local IRQ disable; ICP state is mostly a single CAS over `union kvmppc_icp_state`; resend paths depend on `smp_rmb/wmb/mb` ordering and `resend_map` bits.
- Risks: delivery/reject/resend flows are intentionally racy-but-retried and easy to break; `kvmppc_xics_find_server()` is linear over vCPUs; source migration restore assumes userspace restores ICP/ICS coherently; real-mode support is partial and completed through `kvmppc_xics_rm_complete()`.
- Study notes: read this as two state machines interacting through retries. Track `cppr`, `mfrr`, `pending_pri`, `xisr`, and per-source `P/Q` bits first; most complexity is preserving interrupt semantics across masking, rejection, and migration.

## `sources/bpf-next/arch/powerpc/kvm/book3s_xics.h`
- Purpose: declares the XICS geometry, per-source/per-presenter structures, helper lookups, and real-mode hcall entry points used by the C implementation.
- Important symbols: `KVMPPC_XICS_MAX_ICS_ID`, `KVMPPC_XICS_IRQ_PER_ICS`, `KVMPPC_XICS_FIRST_IRQ`, and `MASKED` define the source namespace; `struct ics_irq_state` stores source routing and pending state; `union kvmppc_icp_state` is the packed atomic presenter image.
- Integration role: `struct kvmppc_xics` owns the VM-wide device state, `struct kvmppc_icp` is attached to `vcpu->arch.icp`, and `kvmppc_xics_find_server()/kvmppc_xics_find_ics()` are the shared lookup primitives used throughout XICS code.
- Dependencies/configuration: entire header is gated by `CONFIG_KVM_XICS`; it depends on `struct kvm`, `struct kvm_vcpu`, Linux bitops sizing, and PowerPC KVM arch fields.
- Risks: the packed `union kvmppc_icp_state` layout is central to the 64-bit CAS logic and must stay compatible with the implementation’s assumptions; `find_server()` is O(number of vCPUs), matching a TODO in the `.c` file.
- Study notes: this header is the compact schema for the XICS state machine. Understanding `pq_state`, `need_resend`, and `resend_map` here makes the larger `.c` flow much easier to follow.

## `sources/bpf-next/arch/powerpc/kvm/book3s_xive.c`
- Purpose: implements the XICS-on-XIVE backend and much of the shared XIVE interrupt routing logic for Book3S guests, including guest-visible XICS hcalls backed by XIVE queues and ESB/TIMA MMIO.
- Important symbols: `xive_vm_ack_pending()` and `xive_vm_scan_interrupts()` translate hardware queue/IPI state into guest-visible XIRR semantics; `xive_vm_h_xirr/h_cppr/h_eoi/h_ipi/h_ipoll()` implement the hcalls; `kvmppc_xive_set_xive()` and `xive_target_interrupt()` manage masking, targeting, and queue accounting.
- Queue/provisioning role: `xive_check_provisioning()` lazily provisions per-priority event queues, `xive_provision_queue()` allocates/configures queue pages, and `kvmppc_xive_attach_escalation()` wires escalation IRQs used to wake host/vCPU context.
- Migration/state role: `xive_get_source()/xive_set_source()` intentionally translate XIVE source state into the legacy XICS migration format; `kvmppc_xive_[gs]et_icp()` save/restore CPPR/MFRR and defer source resends via `delayed_irq`.
- Dependencies: uses XIVE native/OPAL helpers, `book3s_xive.h`, `book3s_xics.h`, irqdomain/irq affinity APIs for passthrough, and KVM PPC guest entry fields like `xive_saved_state`, `xive_cam_word`, and escalation flags.
- Risks: masking/unmasking is tightly coupled to `old_p/old_q`, `in_eoi`, and queue occupancy accounting; rerouted interrupt cleanup in `xive_vm_scan_for_rerouted_irqs()` is correctness-sensitive; migration restore intentionally coalesces some queued/pending cases.
- Study notes: separate three concepts while reading: guest priority (`guest_priority`), actual hardware target (`act_server/act_priority`), and source PQ state. The code is easier if viewed as “legacy XICS semantics projected onto XIVE hardware queues.”

## `sources/bpf-next/arch/powerpc/kvm/book3s_xive.h`
- Purpose: shared type/layout header for XIVE-backed interrupt virtualization, covering per-source state, per-vCPU queue/presenter state, and helper APIs used by both XICS-on-XIVE and XIVE-native devices.
- Important symbols: `struct kvmppc_xive_irq_state` adds XIVE-specific fields (`ipi_number`, passthrough IRQ data, `old_p/old_q`, `eisn`, migration scratch); `struct kvmppc_xive_vcpu` stores queue state, escalation IRQs, and CPPR/MFRR emulation; `struct kvmppc_xive` is the VM device root.
- Helper logic: `kvmppc_xive_select_irq()` switches between emulated IPI and passthrough IRQ backing; `kvmppc_xive_find_source()` maps guest IRQ to source block; `xive_prio_from_guest()` compresses guest priorities into supported XIVE queue priorities.
- Integration role: this header bridges XICS compatibility code and XIVE native code, and reuses XICS constants by including `book3s_xics.h`.
- Dependencies/configuration: gated by `CONFIG_KVM_XICS`; depends on XIVE kernel types like `struct xive_irq_data` and `struct xive_q`, plus KVM arch fields for vCPU state.
- Risks: queue count is fixed at 8 and guest priorities above 6 are collapsed, so callers must preserve the guest-visible mapping separately; `__xive_read_eq()` is a low-level queue primitive and any toggle/index misuse will corrupt interrupt consumption.
- Study notes: this header is effectively the contract between hardware-facing XIVE code and guest-facing KVM code. Track `guest_priority` versus `act_priority`, and `cppr` versus `hw_cppr`, because most later transitions are about reconciling those pairs.

## `sources/bpf-next/arch/powerpc/kvm/book3s_xive_native.c`
- Purpose: implements the KVM XIVE native device, where the guest programs XIVE concepts directly rather than using XICS compatibility abstractions.
- Important symbols: `kvmppc_xive_native_set_source()` creates native sources; `kvmppc_xive_native_set_source_config()` applies server/priority/mask/EISN config; `kvmppc_xive_native_set_queue_config()` binds guest EQ pages into host XIVE queues; `kvmppc_xive_native_mmap()` exposes TIMA and ESB pages.
- Device/control role: `kvm_xive_native_ops` supports `RESET`, `EQ_SYNC`, `NR_SERVERS`, source config groups, queue config groups, and `mmap`; `kvmppc_xive_native_get_vp()/set_vp()` serialize per-vCPU VP state for migration.
- Dependencies: shares most core data structures from `book3s_xive.h`, calls OPAL/XIVE native queue and IRQ configuration APIs, and uses Linux VM fault handlers to map device pages into the guest.
- Integration role: this is the native-mode sibling to `book3s_xive.c`; it reuses common cleanup, target selection, and source-block management helpers while adding native ioctl groups and memory mapping behavior.
- Risks: queue restore pins guest memory pages and assumes valid page size/alignment; ESB/TIMA fault handlers trust source validity and page offsets; reset/sync semantics rely on source masking before queue synchronization.
- Study notes: compared with `book3s_xive.c`, this file is less about emulating XICS semantics and more about exposing controlled slices of real XIVE state to userspace and the guest.

## `sources/bpf-next/arch/powerpc/kvm/booke.c`
- Purpose: core BookE KVM execution engine for PowerPC, covering guest entry/exit, exception prioritization and injection, timer/watchdog handling, register ioctls, guest debug, and VM/vCPU lifecycle glue.
- Important symbols: `kvmppc_booke_irqprio_deliver()` is the exception delivery policy engine; `kvmppc_handle_exit()` is the central exit dispatcher; `kvmppc_vcpu_run()` drives host/guest transitions; `kvmppc_set_msr()`, `kvmppc_set_tcr()`, and `kvmppc_set_tsr()` keep guest architectural state coherent with timers and feature units.
- State/config role: stats descriptors/hardcoded headers define KVM stats layout; BookE interrupt priorities come from `booke.h`; feature blocks for `CONFIG_SPE`, `CONFIG_ALTIVEC`, and `CONFIG_KVM_BOOKE_HV` materially change state handling.
- Dependencies: depends on arch-specific MMU helpers, timing/accounting helpers, BookE assembly entry code, KVM request infrastructure, and CPU feature detection for SPE/FPU/Altivec/debug semantics.
- Integration role: this is the central subarch implementation behind user ioctls (`get_regs`, `set_regs`, `get_sregs`, `set_guest_debug`, `get/set_one_reg`) and the runtime bridge to low-level assembly in `booke_interrupts.S`.
- Risks: interrupt delivery is priority-ordered and MSR-gated, so subtle changes can break nesting or masked-pending behavior; watchdog logic mixes timer callbacks, TSR/TCR atomics, and userspace exits; exit handling must preserve exact host/guest register state across many feature combinations.
- Study notes: read in layers: first the interrupt queueing/delivery helpers, then the guest run/exit loop, then the ioctl state surfaces. The file is broad, but most paths funnel through `kvmppc_core_prepare_to_enter()` and `kvmppc_handle_exit()`.

## `sources/bpf-next/arch/powerpc/kvm/booke.h`
- Purpose: shared BookE KVM definitions for interrupt priority ordering, priority masks, public helper prototypes, and the host/guest debug/interrupt interface.
- Important symbols: `BOOKE_IRQPRIO_*` constants define delivery order and are consumed by both C and assembly; `BOOKE_IRQMASK_EE` and `BOOKE_IRQMASK_CE` group pending exceptions by enabling MSR bit class; `enum int_class` classifies pending interrupt doorbells.
- Integration role: used as the contract between `booke.c`, `booke_emulate.c`, and `booke_interrupts.S`; declares assembly helpers (`kvmppc_load_guest_spe`, `kvmppc_save_guest_spe`) and core exit/SPR helpers.
- Dependencies/configuration: feature-conditioned priority numbering for SPE and AltiVec means the effective table shape depends on kernel config; includes KVM and PowerPC switch/debug definitions.
- Risks: priority indices are ABI-like within this subarch because assembly tables and C arrays assume the same numbering; duplicate extern declarations for some emulation helpers are visible and harmless but signal header drift.
- Study notes: this header is the lookup table for understanding BookE exception flow. Keep it open while reading the C and assembly files because many switch statements and tables use only the numeric priority constants.

## `sources/bpf-next/arch/powerpc/kvm/booke_emulate.c`
- Purpose: emulates privileged BookE instructions and SPR accesses that trap out of the guest, including return-from-interrupt forms, MSR manipulation, and debug/timer/system register accesses.
- Important symbols: `kvmppc_booke_emulate_op()` handles `rfi/rfci/rfdi`, `mfmsr`, `mtmsr`, `wrtee`, and `wrteei`; `kvmppc_booke_emulate_mtspr()` and `kvmppc_booke_emulate_mfspr()` implement a large SPR switch over guest-visible architectural state.
- Integration role: called from the BookE exit path when instruction emulation is needed; updates `vcpu->arch` fields that are later consumed by the core run loop and interrupt delivery logic.
- Dependencies: relies on disassembly helpers (`get_op`, `get_xop`, register field extractors), `booke.h` state helpers, and direct manipulation of `vcpu->arch.shared`, debug regs, TSR/TCR, and IVOR tables.
- Risks: unsupported opcodes or SPRs return `EMULATE_FAIL`, which escalates into program interrupt or userspace-visible failure; debug SPR writes are blocked when userspace owns guest debugging, so debug ownership is a critical behavioral split.
- Study notes: this file is primarily a state mutation table. It is easiest to read by grouping cases into interrupt-return, MSR control, debug SPRs, timer SPRs, and IVPR/IVOR routing registers.

## `sources/bpf-next/arch/powerpc/kvm/booke_interrupts.S`
- Purpose: low-level BookE assembly path for guest entry, guest exit, and per-exception stubs that save guest state, capture trap metadata, and tail-call into `kvmppc_handle_exit()`.
- Important symbols: `KVM_HANDLER`/`KVM_DBG_HANDLER` macros generate IVOR handlers; `kvmppc_resume_host` is the common host-resume path; `__kvmppc_vcpu_run` restores guest state and executes `rfi`; `kvmppc_booke_handler_addr` exports the handler address table used by initialization code.
- Integration role: tightly coupled to `booke.c` and structure offsets from `asm-offsets.h`; it is the concrete implementation behind `kvmppc_booke_handlers` copied into a synthetic IVPR region at init time.
- Dependencies: assumes exact `VCPU_*` offset layout, uses BookE SPRs directly, calls the C exit handler, and conditionally saves SPE state; debug handling has a special path to distinguish host-path versus guest-path debug interrupts.
- Risks: extremely ABI-sensitive. Comments already note dangerous assumptions such as Linux IVPR being `0xc0000000`, the need to avoid faults after IVPR switch, and a small debug-event window around DBSR clearing.
- Study notes: follow the register save/restore protocol rather than the whole file linearly. There are three key phases: trap stub capture, `kvmppc_handle_exit()` callout, and guest re-entry with IVPR/PID/MSR restoration.
