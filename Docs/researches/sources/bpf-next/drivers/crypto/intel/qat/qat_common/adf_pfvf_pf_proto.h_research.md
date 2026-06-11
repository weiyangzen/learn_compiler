# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_proto.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_pf_proto.h`
Purpose/role: PF protocol public entry points. Important symbols: `adf_send_pf2vf_msg()` and `adf_enable_pf2vf_comms()`.
Dependencies/integration: used by higher-level PF notification code and SR-IOV setup. Risks/study notes: minimal surface; the real logic is in the `.c`.
