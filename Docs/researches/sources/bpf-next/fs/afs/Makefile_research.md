# Research: sources/bpf-next/fs/afs/Makefile

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/afs/Makefile`
Purpose: declares the AFS client object list. `kafs-y` aggregates protocol, directory, server, volume, security, callback, and write-path objects; `proc.o` is conditional on `CONFIG_PROC_FS`.
Integration role: shows subsystem breadth and that the visible files are part of a much larger client. Study notes: `obj-$(CONFIG_AFS_FS) := kafs.o` makes the client a single composite object.
