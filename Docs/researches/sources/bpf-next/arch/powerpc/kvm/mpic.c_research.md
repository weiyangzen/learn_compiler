# Research: sources/bpf-next/arch/powerpc/kvm/mpic.c

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/mpic.c`
- Purpose: in-kernel emulation of Freescale/OpenPIC MPIC, including MMIO register model, interrupt routing, CPU destination state, timers/IPIs/MSI, and KVM device integration.
- Important symbols/config: `struct openpic` is the controller model; `irq_source`, `irq_dest`, and `irq_queue` represent source/destination arbitration; `openpic_update_irq()` and `openpic_iack()` implement priority delivery and servicing transitions; `kvm_mpic_ops` exposes the device. Supports `KVM_DEV_TYPE_FSL_MPIC_20` and `_42`.
- Dependencies: uses KVM MMIO bus/device APIs, IRQ routing, userspace device attrs, and vCPU interrupt hooks like `kvm_vcpu_ioctl_interrupt()` / `kvmppc_core_dequeue_external()`.
- Integration role: provides the in-kernel interrupt controller backend for BookE guests using MPIC rather than XICS/XIVE.
- Risks: complex state machine with pending/activity/mask/delivery mode/servicing queues. Edge-triggered non-INT outputs are explicitly odd. Concurrency correctness relies on `opp->lock` around almost all state mutations.
- Study notes: study address-space partitioning first (`openpic_*_mmio` regions), then source update logic, then IACK/EOI servicing flow.
