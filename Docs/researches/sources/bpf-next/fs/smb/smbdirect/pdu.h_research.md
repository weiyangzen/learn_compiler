# Research: sources/bpf-next/fs/smb/smbdirect/pdu.h

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/pdu.h`
- Purpose: on-wire SMB Direct protocol constants and packed message layouts visible in this subset.
- Important symbols/configuration: `SMBDIRECT_V1`, `SMBDIRECT_MIN_RECEIVE_SIZE`, `SMBDIRECT_MIN_FRAGMENTED_SIZE`, `struct smbdirect_negotiate_req`, `..._resp`, `struct smbdirect_data_transfer`, and `SMBDIRECT_FLAG_RESPONSE_REQUESTED`.
- Dependencies: endian integer types and consumers in connect/accept/connection paths.
- Integration role: protocol contract for negotiation and data messages; all parsing and serialization elsewhere is built around these packed structs.
- Risks: packed structs and explicit endian conversions must remain consistent with spec and DMA buffer layout; `data_offset`/`data_length` validation in `connection.c` is critical because payload follows inline.
- Study notes: `SMBDIRECT_DATA_MIN_HDR_SIZE` and `SMBDIRECT_DATA_OFFSET` document the fixed header geometry even though code often uses `offsetof()`/literal `24`.
