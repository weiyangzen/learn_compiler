# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/adf_c3xxxvf_hw_data.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxxvf/adf_c3xxxvf_hw_data.c`
VF-oriented hardware data initializer for c3xxx. It exposes fixed single-accelerator/single-AE topology, VF ISR alloc/free hooks, VF-to-PF admin notifications (`adf_vf2pf_notify_init`, shutdown), no-op admin/arbiter/error-correction functions, and gen2 VF PFVF/csr/dc ops. Dependencies are gen2 virtual-function helpers and PFVF messaging. Integration role: makes the common lifecycle work for a VF that delegates most privileged actions to its PF. Risk/study note: instance indexing is updated via `adf_devmgr_update_class_index()`, so VF attach/detach affects user-visible instance numbering.
