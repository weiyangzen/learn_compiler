# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c62xvf/adf_c62xvf_hw_data.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62xvf/adf_c62xvf_hw_data.c`
VF hw-data initializer for c62x. It is effectively the c3xxx VF pattern with c62x-specific constants and class name: fixed one-AE/one-accelerator topology, VF ISR hooks, VF2PF admin init/shutdown, no-op privileged operations, and gen2 VF PFVF/csr/dc ops. Integration role is identical: expose a minimal VF device model to the common core. Risk note: privileged state is delegated, so failures often surface later through PFVF messaging rather than local checks.
