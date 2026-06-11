# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_la.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/icp_qat_fw_la.h`
Lookaside crypto firmware ABI for cipher/auth/authenc-style operations. It defines LA command IDs, service-specific flags, cipher/auth content descriptor control headers, request parameter structs, and LA response layout.

Integration role is direct: `qat_algs.c` builds `icp_qat_fw_la_bulk_req` and configures these fields to drive AES/HMAC operations. Risks/study notes: content descriptor offsets are in 8-byte units, slice chaining is encoded through `next_curr_id`, and the flag space mixes protocol, partial-operation, IV format, and state-update semantics.
