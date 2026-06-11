# Research: sources/bpf-next/include/linux/vmw_vmci_api.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vmw_vmci_api.h`
Thin public kernel API for VMware VMCI services: datagrams, doorbells, event subscription, context queries, and queue-pair I/O. Most symbols are function prototypes layered on types from `vmw_vmci_defs.h`; `VMCI_KERNEL_API_VERSION` is currently pinned to v2, and `vmci_vsock_cb` exposes host/guest socket state changes. Integration is with the VMCI core driver and possibly vsock users; study error returns and lifetime/ownership rules because this header exposes handles but not implementations.
