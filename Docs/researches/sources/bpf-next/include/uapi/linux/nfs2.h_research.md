# Research: sources/bpf-next/include/uapi/linux/nfs2.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfs2.h`
Purpose: NFSv2-specific protocol constants and filehandle/procedure definitions. Important symbols: limits, `enum nfs2_ftype`, `struct nfs2_fh`, `NFSPROC_*`. Integration role: supports old NFSv2 mount/protocol tooling and mount ABI structs. Risks/study notes: file type numeric values differ from later NFS versions.
