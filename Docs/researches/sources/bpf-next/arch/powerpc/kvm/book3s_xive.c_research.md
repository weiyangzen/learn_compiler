# Research: sources/bpf-next/arch/powerpc/kvm/book3s_xive.c

Source group: `group-000831-b5a6abc8434c`
Grouped report: `Docs/researches/groups/group-000831-b5a6abc8434c_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_xive.c`
- Purpose: implements the XICS-on-XIVE backend and much of the shared XIVE interrupt routing logic for Book3S guests, including guest-visible XICS hcalls backed by XIVE queues and ESB/TIMA MMIO.
- Important symbols: `xive_vm_ack_pending()` and `xive_vm_scan_interrupts()` translate hardware queue/IPI state into guest-visible XIRR semantics; `xive_vm_h_xirr/h_cppr/h_eoi/h_ipi/h_ipoll()` implement the hcalls; `kvmppc_xive_set_xive()` and `xive_target_interrupt()` manage masking, targeting, and queue accounting.
- Queue/provisioning role: `xive_check_provisioning()` lazily provisions per-priority event queues, `xive_provision_queue()` allocates/configures queue pages, and `kvmppc_xive_attach_escalation()` wires escalation IRQs used to wake host/vCPU context.
- Migration/state role: `xive_get_source()/xive_set_source()` intentionally translate XIVE source state into the legacy XICS migration format; `kvmppc_xive_[gs]et_icp()` save/restore CPPR/MFRR and defer source resends via `delayed_irq`.
- Dependencies: uses XIVE native/OPAL helpers, `book3s_xive.h`, `book3s_xics.h`, irqdomain/irq affinity APIs for passthrough, and KVM PPC guest entry fields like `xive_saved_state`, `xive_cam_word`, and escalation flags.
- Risks: masking/unmasking is tightly coupled to `old_p/old_q`, `in_eoi`, and queue occupancy accounting; rerouted interrupt cleanup in `xive_vm_scan_for_rerouted_irqs()` is correctness-sensitive; migration restore intentionally coalesces some queued/pending cases.
- Study notes: separate three concepts while reading: guest priority (`guest_priority`), actual hardware target (`act_server/act_priority`), and source PQ state. The code is easier if viewed as “legacy XICS semantics projected onto XIVE hardware queues.”
