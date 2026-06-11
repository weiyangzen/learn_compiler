# Research: sources/bpf-next/fs/xfs/scrub/listxattr.h

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/listxattr.h`
- Purpose: callback typedefs and public xattr-walk API.
- Important symbols: `xchk_xattr_fn`, `xchk_xattrleaf_fn`, `xchk_xattr_walk`.
- Dependencies/integration: used by scrub modules needing read-only enumeration of attr names/values.
- Risks/study notes: callback contract differs for local vs remote attrs because remote entries pass `value = NULL` and only length metadata.
