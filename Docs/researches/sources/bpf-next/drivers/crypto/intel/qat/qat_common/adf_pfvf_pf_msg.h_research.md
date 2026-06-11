# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_msg.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_msg.h`
Purpose/role: PF-side messaging declarations and `CONFIG_PCI_IOV` stubs. Important symbols: notification helpers, `adf_pf2vf_blkmsg_provider`, and the two provider prototypes.
Dependencies/integration: included by PF protocol and SR-IOV code. Risks/study notes: the non-IOV build path compiles away notifications entirely; the provider prototype parameter name typo (`comapt`) is harmless but confirms this header is strictly declarative.
