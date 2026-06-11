# Research: sources/bpf-next/include/uapi/sound/sof/header.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/sound/sof/header.h`
Purpose: generic SOF header wrappers for non-IPC payloads and topology manifest TLVs. Key types are `sof_abi_hdr`, `sof_manifest_tlv`, and `sof_manifest`; integration is blob validation/versioning, with risks around packed/flexible-array layout and endianness (`__le16`, `__le32`) in manifest data.
