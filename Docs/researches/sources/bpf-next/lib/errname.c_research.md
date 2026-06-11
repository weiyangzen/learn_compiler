# Research: sources/bpf-next/lib/errname.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/errname.c`
- Purpose: small errno-to-name lookup used to render symbolic names like `EIO` / `-EIO`.
- Important symbols/config: sparse tables `names_0[]` and `names_512[]`, compile-time guards via `BUILD_BUG_ON_ZERO`, `__errname()` for internal lookup, `errname()` for public signed formatting; special cases for `CONFIG_MIPS` and alias errnos.
- Dependencies/integration: relies on architecture errno numbering from `<linux/errno.h>` and `abs()` from kernel math helpers.
- Risks/study notes: only enumerated errnos return strings, sparse arches waste some table space, and the tables deliberately store `"-EFOO"` so positive inputs can return `name + 1`.
