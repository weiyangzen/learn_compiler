# Research: sources/bpf-next/fs/nfsd/blocklayoutxdr.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/blocklayoutxdr.c`
- Purpose: XDR codec for NFSD block and SCSI pNFS layout payloads.
- Important symbols/configuration: `nfsd4_block_encode_layoutget` serializes extent arrays; `nfsd4_block_encode_getdeviceinfo` plus `nfsd4_block_encode_volume` emit device descriptions; `nfsd4_block_decode_layoutupdate` and `nfsd4_scsi_decode_layoutupdate` parse client layoutcommit updates into `iomap` arrays with alignment validation.
- Dependencies/integration: Called by `blocklayout.c` layout ops; depends on `xdr_stream`, server XDR helpers, deviceid encoding, and pNFS block/scsi wire sizes from the header.
- Risks/study notes: Decode paths trust only tightly size-checked buffers and reject any non-`PNFS_BLOCK_READWRITE_DATA` block extent state. Allocation failures map to protocol delay/resource errors rather than generic I/O failures.
