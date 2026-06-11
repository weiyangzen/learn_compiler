# Research: sources/bpf-next/fs/overlayfs/Makefile

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/overlayfs/Makefile`
- Purpose: overlayfs object composition for kernel build.
- Important symbols/config: `obj-$(CONFIG_OVERLAY_FS) += overlay.o` and `overlay-objs := super.o namei.o util.o inode.o file.o dir.o readdir.o copy_up.o export.o params.o xattrs.o`.
- Dependencies/integration: shows this subset participates in a larger overlayfs module with inode/file/dir/copy-up/export split.
- Risks/study notes: useful as a map of subsystem boundaries; `copy_up.c`, `dir.c`, `export.c`, `file.c`, and `inode.c` are core pieces rather than optional helpers.
