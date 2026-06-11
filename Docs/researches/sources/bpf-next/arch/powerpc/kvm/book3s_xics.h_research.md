# Research: sources/bpf-next/arch/powerpc/kvm/book3s_xics.h

Source group: `group-000831-b5a6abc8434c`
Grouped report: `Docs/researches/groups/group-000831-b5a6abc8434c_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_xics.h`
- Purpose: declares the XICS geometry, per-source/per-presenter structures, helper lookups, and real-mode hcall entry points used by the C implementation.
- Important symbols: `KVMPPC_XICS_MAX_ICS_ID`, `KVMPPC_XICS_IRQ_PER_ICS`, `KVMPPC_XICS_FIRST_IRQ`, and `MASKED` define the source namespace; `struct ics_irq_state` stores source routing and pending state; `union kvmppc_icp_state` is the packed atomic presenter image.
- Integration role: `struct kvmppc_xics` owns the VM-wide device state, `struct kvmppc_icp` is attached to `vcpu->arch.icp`, and `kvmppc_xics_find_server()/kvmppc_xics_find_ics()` are the shared lookup primitives used throughout XICS code.
- Dependencies/configuration: entire header is gated by `CONFIG_KVM_XICS`; it depends on `struct kvm`, `struct kvm_vcpu`, Linux bitops sizing, and PowerPC KVM arch fields.
- Risks: the packed `union kvmppc_icp_state` layout is central to the 64-bit CAS logic and must stay compatible with the implementation’s assumptions; `find_server()` is O(number of vCPUs), matching a TODO in the `.c` file.
- Study notes: this header is the compact schema for the XICS state machine. Understanding `pq_state`, `need_resend`, and `resend_map` here makes the larger `.c` flow much easier to follow.
