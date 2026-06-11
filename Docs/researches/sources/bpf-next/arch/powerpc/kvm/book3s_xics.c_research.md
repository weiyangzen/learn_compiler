# Research: sources/bpf-next/arch/powerpc/kvm/book3s_xics.c

Source group: `group-000831-b5a6abc8434c`
Grouped report: `Docs/researches/groups/group-000831-b5a6abc8434c_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_xics.c`
- Purpose: implements the in-kernel KVM Book3S XICS interrupt controller, split into ICS source state and ICP per-vCPU presenter state, plus the guest hypercall surface (`H_XIRR`, `H_CPPR`, `H_EOI`, `H_IPI`, `H_IPOLL`).
- Important symbols: `ics_deliver_irq()` updates per-source `pq_state`; `icp_try_update()` is the core atomic ICP state transition helper; `icp_deliver_irq()` handles delivery, rejection, resend bookkeeping, and masked-pending behavior; `icp_down_cppr()` folds CPPR lowering, resend, and synthetic IPI handling.
- Device/config role: `kvm_xics_ops` exposes the KVM device, `xics_set_source()/xics_get_source()` implement source migration/state ioctls, `kvmppc_xics_[gs]et_icp()` serialize ICP register state, and `kvmppc_xics_connect_vcpu()` attaches per-vCPU ICP presenters.
- Dependencies: relies on `book3s_xics.h` data structures, KVM PPC helpers (`kvmppc_book3s_queue_irqprio`, `kvm_notify_acked_irq`, `kvmppc_fast_vcpu_kick`), PowerPC hcall numbers from `asm/hvcall.h`, and Linux debugfs/seq_file for runtime inspection.
- Concurrency model: ICS state uses `arch_spin_lock` plus local IRQ disable; ICP state is mostly a single CAS over `union kvmppc_icp_state`; resend paths depend on `smp_rmb/wmb/mb` ordering and `resend_map` bits.
- Risks: delivery/reject/resend flows are intentionally racy-but-retried and easy to break; `kvmppc_xics_find_server()` is linear over vCPUs; source migration restore assumes userspace restores ICP/ICS coherently; real-mode support is partial and completed through `kvmppc_xics_rm_complete()`.
- Study notes: read this as two state machines interacting through retries. Track `cppr`, `mfrr`, `pending_pri`, `xisr`, and per-source `P/Q` bits first; most complexity is preserving interrupt semantics across masking, rejection, and migration.
