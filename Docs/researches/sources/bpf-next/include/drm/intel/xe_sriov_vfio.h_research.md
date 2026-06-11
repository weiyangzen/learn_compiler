# Research: sources/bpf-next/include/drm/intel/xe_sriov_vfio.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/xe_sriov_vfio.h`
Prototype-only interface for VFIO/SR-IOV support in Xe, covering PF lookup, migration support queries, FLR preparation/wait, suspend/resume, stop-copy/resume-data entry/exit, error state, and user-buffer migration data IO. It depends on `pci_dev`, `xe_device`, and user-pointer types, and integrates between VFIO-facing code and the PF control plane; the main risk is sequencing, because many operations are paired enter/exit transactions and all assume a nonzero VF ID.
