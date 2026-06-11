# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_msg.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_msg.h`
Purpose/role: VF-side messaging declarations with `CONFIG_PCI_IOV` gating. Important symbols: the six VF helper prototypes in IOV builds and stubbed init/shutdown helpers otherwise.
Dependencies/integration: included by VF code paths that bring up PF communication. Risks/study notes: the interface surface itself changes with build config; non-IOV builds do not even declare the request/capability helpers.
