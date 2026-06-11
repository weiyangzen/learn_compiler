# Research: sources/bpf-next/virt/kvm/vfio.c

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpf-next/virt/kvm/vfio.c`
Implements the KVM-side VFIO pseudo-device (`KVM_DEV_TYPE_VFIO`) that associates VFIO group/device files with a VM and tracks DMA coherency state. Main flows are device creation (`kvm_vfio_create()`), VFIO fd add/remove (`kvm_vfio_file_add()`, `kvm_vfio_file_del()`), attribute dispatch (`kvm_vfio_set_attr()`, `kvm_vfio_has_attr()`), and final cleanup (`kvm_vfio_release()`).

It resolves VFIO functions at runtime via `symbol_get()` (`vfio_file_set_kvm`, `vfio_file_enforced_coherent`, `vfio_file_is_valid`, and optionally `vfio_file_iommu_group`), which decouples from VFIO build/link presence. Integration role is bridging KVM device ioctls to VFIO registration and, on `CONFIG_SPAPR_TCE_IOMMU`, attaching/releasing IOMMU groups for sPAPR TCE.

Risk/study notes: coherency is recomputed across all attached files after every add/remove because domains may be shared; lifetime mixes file refs, KVM device refs, and optional iommu_group refs; runtime `symbol_get()` failure degrades functionality silently into “unsupported/invalid” behavior.
