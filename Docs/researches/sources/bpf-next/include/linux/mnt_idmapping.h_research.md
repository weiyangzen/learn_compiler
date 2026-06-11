# Research: sources/bpf-next/include/linux/mnt_idmapping.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mnt_idmapping.h`
- Defines mount-idmapped UID/GID abstractions `vfsuid_t` and `vfsgid_t`, plus conversion helpers between VFS-visible ids, kernel ids, and filesystem user namespaces.
- Important symbols: sentinel mappings `nop_mnt_idmap` and `invalid_mnt_idmap`, constructors `VFSUIDT_INIT`/`VFSGIDT_INIT`, conversions `make_vfsuid()`, `from_vfsuid()`, `mapped_fsuid()`, and validity/equality helpers.
- Dependencies are explicit on `uidgid.h`, `struct mnt_idmap`, and `struct user_namespace`; callers are VFS/filesystems that need correct id translation at mount boundaries.
- Risks/study notes: this API is intentionally type-separating so code does not mix raw `uid_t`/`gid_t` with mapped kernel ids. Invalid mappings deliberately propagate as `-1`; review all call sites for “has mapping” checks before committing ids to inode metadata.
