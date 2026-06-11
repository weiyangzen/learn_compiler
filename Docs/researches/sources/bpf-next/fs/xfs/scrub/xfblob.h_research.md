# Research: sources/bpf-next/fs/xfs/scrub/xfblob.h

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/xfblob.h`
- Purpose: exported API for blob storage and convenience wrappers for `struct xfs_name`.
- Important symbols: `struct xfblob`, `xfblob_cookie`, CRUD-style blob functions, `xfblob_bytes`, `xfblob_truncate`, plus `xfblob_storename` / `xfblob_loadname`.
- Dependencies: `xfs_name` consumers can use the helper wrappers without directly handling blob byte payloads.
- Integration role: lightweight public surface over `xfblob.c` for variable-length scratch data in scrub/repair code.
- Risks: `xfblob_loadname` trusts the caller-provided `size` and then sets `xname->len = size`; real size mismatch protection only comes from `xfblob_load`.
- Study notes: this header is intentionally tiny because all storage policy lives in `xfblob.c`; the wrappers mainly remove boilerplate around name payload handling.
