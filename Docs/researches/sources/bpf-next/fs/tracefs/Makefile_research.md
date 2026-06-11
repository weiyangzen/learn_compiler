# Research: sources/bpf-next/fs/tracefs/Makefile

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/tracefs/Makefile`
- Purpose: build manifest for tracefs.
- Important symbols/configuration: `tracefs-objs := inode.o event_inode.o`; final object built only with `CONFIG_TRACING`.
- Integration role: shows tracefs core is split between static inode/mount code and dynamic eventfs support.
- Study notes: `event_inode.o` is not a separate filesystem; it is linked into tracefs.
