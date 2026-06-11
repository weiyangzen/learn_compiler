# Research: sources/bpf-next/fs/hostfs/Makefile

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hostfs/Makefile`
- Purpose: build rules for the UML `hostfs` filesystem.
- Important symbols/configuration: `hostfs-objs := hostfs_kern.o`; `hostfs-builtin-$(CONFIG_HOSTFS)` adds `hostfs_user.o` and `hostfs_user_exp.o`; `obj-$(CONFIG_HOSTFS) += hostfs.o`; includes `arch/um/scripts/Makefile.rules`.
- Dependencies: `CONFIG_HOSTFS` and UML-specific build rules.
- Integration role: splits kernel-side VFS code from user-side syscall wrappers and symbol exports, matching UML’s host/guest boundary.
- Risks/study notes: `hostfs_user.o` becomes builtin-only via `hostfs-builtin-*`, so linkage expectations differ from standard module layouts.
