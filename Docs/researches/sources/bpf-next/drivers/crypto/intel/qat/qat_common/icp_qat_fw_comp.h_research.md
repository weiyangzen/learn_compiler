# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_comp.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_comp.h`
Compression firmware ABI: command IDs, session/request flags, request/response structs, state structs, CRC data layout, and RAM-bank configuration helpers. It extends `icp_qat_fw.h` for compression and decompression services.

Important symbols include `struct icp_qat_fw_comp_req`, `ICP_QAT_FW_COMP_FLAGS_BUILD`, `ICP_QAT_FW_COMP_REQ_PARAM_FLAGS_BUILD`, and `struct icp_qat_fw_comp_resp`. Study notes: this file is heavily bitfield-driven and doubles as hardware protocol documentation; incorrect flag packing or size assumptions would break firmware interoperability.
