# Research: sources/bpf-next/include/linux/nfs.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfs.h`
- Purpose: core kernel-side NFS protocol constants and filehandle helpers shared across versions.
- Key symbols: `NFS_LOCALIO_PROGRAM`, `nfs_fh`, `nfs_compare_fh()`, `nfs_copy_fh()`, `nfs3_stable_how`, `nfs_fhandle_hash()`.
- Dependencies/integration: builds on sunrpc and uapi NFS definitions; localio program numbers are explicitly non-uapi/private.
- Risks/study notes: `nfs_compare_fh()` returns zero on equality, matching `memcmp` style; hash helper intentionally matches Wireshark CRC convention.
