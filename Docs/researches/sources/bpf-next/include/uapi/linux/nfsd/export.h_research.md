# Research: sources/bpf-next/include/uapi/linux/nfsd/export.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfsd/export.h`
Purpose: public export-flag ABI for nfsd exports. Important symbols: client ID/key maxima, `NFSEXP_*` flags, `NFSEXP_ALLFLAGS`, `NFSEXP_SECINFO_FLAGS`, transport security policy bits. Integration role: export configuration userspace and kernel agree on squashing, subtree, v4root, pNFS, TLS policy semantics. Risks/study notes: comments require parallel updates in kernel export flag string tables.
