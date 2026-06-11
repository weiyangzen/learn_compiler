# Research: sources/bpf-next/fs/gfs2/Makefile

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/Makefile`
- Purpose: defines the GFS2 object composition.
- Important symbols/config: `gfs2-y` lists core objects; `gfs2-$(CONFIG_GFS2_FS_LOCKING_DLM)` conditionally adds `lock_dlm.o`; `ccflags-y := -I$(src)` exposes local headers.
- Dependencies/integration: build graph makes `gfs2.o` the aggregate for `CONFIG_GFS2_FS`.
- Risks: none at runtime, but it is the authoritative visible map of this subset’s module composition.
- Study notes: this subset includes metadata, dir, inode, logging, quota, recovery, and address-space code as separate translation units.
