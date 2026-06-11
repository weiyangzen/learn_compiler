# Research: sources/bpf-next/include/xen/interface/xen-mca.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/interface/xen-mca.h`
- Purpose: x86 Xen machine-check architecture ABI for error fetch/ack, notification, CPU info, MSR injection, and exported MCE log structures.
- Important symbols: `__HYPERVISOR_mca`, `XEN_MCA_INTERFACE_VERSION`, `MC_TYPE_*`, `mcinfo_*` record structs, `mc_info`, helper macros `x86_mcinfo_first/next`, inline `x86_mcinfo_lookup`, `struct xen_mc`, `struct xen_mce`, `struct xen_mce_log`.
- Dependencies/integration: defines both hypercall-facing structs and log/shared-format structs intended for dom0/userspace tooling.
- Risks: record walking depends on embedded `size` fields being valid; malformed data can break iteration. Comments note struct layout stability requirements for userspace `mcelog`.
- Study notes: this file mixes protocol, parsing helpers, and userspace-facing log format; keep those roles distinct.
