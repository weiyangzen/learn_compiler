# Research: sources/bpf-next/fs/Makefile

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/Makefile`
- Purpose: top-level filesystem build orchestration.
- Dependencies/integration: relevant entries are `obj-$(CONFIG_NETFS_SUPPORT) += netfs/`, `obj-$(CONFIG_9P_FS) += 9p/`, `obj-$(CONFIG_FS_POSIX_ACL) += posix_acl.o`, and `obj-$(CONFIG_ADFS_FS) += adfs/`. Study note: placement shows 9P is a netfs consumer layered atop common VFS and optional ACL infrastructure.
