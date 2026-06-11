# Research: sources/bpf-next/fs/nfs/Makefile

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/nfs/Makefile`
Purpose: NFS client build composition file. Important symbols/configuration: `nfs-y` object list for the core client, conditional inclusion of `fscache.o` under `CONFIG_NFS_FSCACHE`, and separate module/object lists for v2/v3/v4 plus pNFS layout subdirs. Integration role: this is the concrete build linkage point showing that FS-Cache support in NFS is optional and additive. Study note: use this file to trace which Kconfig options pull in which client-side implementation units.
