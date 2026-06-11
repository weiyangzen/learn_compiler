# Research: sources/bpf-next/fs/ocfs2/dlm/Makefile

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/Makefile`
Build glue for the OCFS2 DLM objects. When `CONFIG_OCFS2_FS_O2CB` is enabled it links `ocfs2_dlm.o` from `dlmdomain.o`, `dlmdebug.o`, `dlmthread.o`, `dlmrecovery.o`, `dlmmaster.o`, `dlmast.o`, `dlmconvert.o`, `dlmlock.o`, and `dlmunlock.o`. Integration role is purely configuration/build composition, but it identifies the subsystem split between membership/mastering, recovery, AST handling, and lock/unlock/convert paths. Study note: this file is the quickest map of the DLM implementation surface.
