# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_utils.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_pfvf_utils.h`
Purpose/role: shared PFVF helper declarations plus field-format structs and compatibility checker. Important symbols: `ADF_PFVF_MSG_ACK_*` timing constants, `struct pfvf_field_format`, `struct pfvf_csr_format`, and `adf_vf_compat_checker()`.
Dependencies/integration: included by transport/protocol code on both PF and VF sides. Risks/study notes: the timing constants are central to polling/ack behavior, while `adf_vf_compat_checker()` intentionally treats newer VFs as “unknown” rather than immediately incompatible.
