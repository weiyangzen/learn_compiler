# Research: sources/bpf-next/fs/nfs/filelayout/filelayout.h

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/filelayout/filelayout.h`
- Purpose: shared declarations for the pNFS file-layout driver and device helper.
- Important types/constants: `NFS4_PNFS_MAX_STRIPE_CNT`, `NFS4_PNFS_MAX_MULTI_CNT`, `enum stripetype4`, `struct nfs4_file_layout_dsaddr`, `struct nfs4_filelayout_segment`, `struct nfs4_filelayout`.
- Helper APIs: `FILELAYOUT_FROM_HDR()`, `FILELAYOUT_LSEG()`, `FILELAYOUT_DEVID_NODE()`, `filelayout_test_devid_invalid()`, plus declarations for DS selection/indexing/deviceid allocation helpers.
- Integration role: defines the ABI between `filelayout.c` and `filelayoutdev.c`, especially device-address ownership and segment geometry fields.
- Risks/study notes: array sizing is constrained deliberately to keep stripe index storage compact (`u8`), which shapes later validation logic in the decoder.
