# Research: sources/bpf-next/fs/hostfs/hostfs_user_exp.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hostfs/hostfs_user_exp.c`
- Purpose: exports hostfs user-wrapper symbols for GPL consumers.
- Important symbols: `EXPORT_SYMBOL_GPL(...)` lines for every wrapper in `hostfs_user.c`.
- Dependencies: module export infrastructure and declarations from `hostfs.h`.
- Integration role: makes the user-side helpers link-visible when `hostfs` is built in the UML environment that expects split objects.
- Risks/study notes: purely linkage plumbing; any prototype drift with `hostfs.h` or implementation drift with `hostfs_user.c` would surface at link/runtime boundaries.
