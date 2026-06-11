# Research: sources/bpf-next/arch/powerpc/kvm/book3s_64_vio.c

Source group: `group-000828-86613d0591ab`
Grouped report: `Docs/researches/groups/group-000828-86613d0591ab_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_64_vio.c`
Implements sPAPR virtual I/O TCE management for Book3S KVM: userspace-created TCE tables, IOMMU-group attachment, and the `H_*TCE*` hypercalls used by guests.

- Important symbols/configuration:
  - `kvm_vm_ioctl_create_spapr_tce()` creates a TCE table object exposed as an anon-inode fd and mmap-able sparse page array.
  - `kvm_spapr_tce_attach_iommu_group()` / `kvm_spapr_tce_release_iommu_group()` bind host IOMMU tables to a guest LIOBN.
  - `kvmppc_tce_validate()` verifies that guest TCEs resolve to valid userspace-backed mappings before installation.
  - `kvmppc_h_put_tce()`, `kvmppc_h_put_tce_indirect()`, `kvmppc_h_stuff_tce()`, `kvmppc_h_get_tce()` implement guest hypercalls.
  - `kvmppc_tce_iommu_map()` / `_unmap()` synchronize guest TCE state into attached host IOMMU tables.
- Dependencies:
  - Linux IOMMU/table-group APIs, `mm_iommu_*` userspace-to-HPA translation helpers, RCU/kref/list APIs, KVM memslot lookup.
- Integration role:
  - `book3s_hv.c` dispatches the TCE hypercalls to this file when `CONFIG_SPAPR_TCE_IOMMU` is enabled.
  - This is the bridge between guest DMA windows and host IOMMU programming.
- Risks:
  - Multiple lifetimes overlap: guest table fd lifetime, attached IOMMU table references, and RCU-delayed teardown.
  - `H_PUT_TCE_INDIRECT` validates then rereads userspace TCEs; the file comments explain why this is safe but failure modes can become messy.
  - `kvmppc_tce_put()` silently drops writes if backing-page allocation fails after a nonzero TCE needs storage.
- Study notes:
  - Separate “emulated table storage” from “host IOMMU mirroring”; both are updated on successful TCE operations, but by different helpers.
