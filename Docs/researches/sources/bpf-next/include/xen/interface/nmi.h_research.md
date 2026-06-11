# Research: sources/bpf-next/include/xen/interface/nmi.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/nmi.h`
- Purpose: NMI hypercall ABI and x86-oriented NMI reason bit definitions.
- Important symbols: `XEN_NMIREASON_*` bitmasks, `XENNMI_register_callback`, `XENNMI_unregister_callback`, and `struct xennmi_callback`.
- Dependencies/integration: includes `xen.h`; used via `__HYPERVISOR_nmi_op`.
- Risks: comments say registration only meaningfully works for dom0 vcpu0; other callers get `EINVAL`. Reason bits are described as currently x86-specific.
- Study notes: small file, but its values are part of the guest/hypervisor contract.
