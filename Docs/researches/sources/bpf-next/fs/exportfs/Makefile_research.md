# Research: sources/bpf-next/fs/exportfs/Makefile

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/exportfs/Makefile`
- Minimal build glue for generic export support.
- `obj-$(CONFIG_EXPORTFS) += exportfs.o` and `exportfs-objs := expfs.o` mean the whole module is a single compilation unit gated by `CONFIG_EXPORTFS`.
- Integration role: exposes the generic inode/filehandle translation code to filesystems and NFS export users; no local policy beyond Kbuild composition.
