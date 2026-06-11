# Research: sources/bpf-next/fs/jfs/jfs_xattr.h

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_xattr.h`
- Purpose: defines on-disk extended-attribute list layout and declares xattr/security entry points.
- Important symbols/configuration: `struct jfs_ea` and `struct jfs_ea_list`; size/iteration macros `EA_SIZE`, `NEXT_EA`, `FIRST_EA`, `EALIST_SIZE`, `END_EALIST`; limits `MAXEASIZE`/`MAXEALISTSIZE`.
- Dependencies/integration: xattr setters/getters use `tid_t`, so EA updates participate in transaction/journal logic even though implementation is not shown here; security initialization is conditionally compiled under `CONFIG_JFS_SECURITY`.
- Risks/study notes: layout is variable-length and OS/2-compatibility influenced; callers must validate bounds carefully because iteration is macro-based over raw packed storage.
