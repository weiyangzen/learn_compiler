# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw.h`
Base firmware ABI header shared by crypto, compression, admin, and PKE requests. It defines common request/response headers, generic mid-section fields, common flag setters/getters, response status extraction, and slice IDs.

This is foundational integration surface for all QAT firmware-facing code. Study notes: `QAT_FIELD_SET/GET` macros underpin most bitfield builders, request/response sizes are hardware ABI sensitive, and all struct layout assumptions are effectively wire format constraints.
