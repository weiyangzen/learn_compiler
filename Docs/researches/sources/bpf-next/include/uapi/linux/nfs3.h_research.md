# Research: sources/bpf-next/include/uapi/linux/nfs3.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfs3.h`
Purpose: NFSv3 protocol constants and procedure IDs. Important symbols: larger limits/filehandle sizes, access flags, `enum nfs3_createmode`, FS property bits, `enum nfs3_ftype`, `nfs3_time_how`, `struct nfs3_fh`, `NFS3PROC_*`. Integration role: shared reference for v3 client/server/message code and mount data. Risks/study notes: relies on `PATH_MAX`/`NAME_MAX` and preserves wire-visible numeric procedure IDs.
