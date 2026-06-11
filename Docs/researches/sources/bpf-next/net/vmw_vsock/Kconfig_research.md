# Research: sources/bpf-next/net/vmw_vsock/Kconfig

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/vmw_vsock/Kconfig`
- Purpose: build-time configuration for the VSOCK subsystem and transports.
- Important symbols/config: `CONFIG_VSOCKETS`, `CONFIG_VSOCKETS_DIAG`, transport modules `VSOCKETS_LOOPBACK`, `VMWARE_VMCI_VSOCKETS`, `VIRTIO_VSOCKETS`, `VIRTIO_VSOCKETS_COMMON`, `HYPERV_VSOCKETS`.
- Dependencies: each transport depends on `VSOCKETS` plus its platform bus (`VMWARE_VMCI`, `VIRTIO`, `HYPERV_VMBUS`); loopback and virtio select `VIRTIO_VSOCKETS_COMMON`.
- Integration role: documents the transport-pluggable structure of PF_VSOCK even though no implementation files are shown here.
- Risks: transport availability is entirely config-dependent; `VSOCKETS_DIAG` defaults on and exposes monitoring.
- Study notes: in this work item it serves mainly as a configuration boundary reference, not an implementation surface.
