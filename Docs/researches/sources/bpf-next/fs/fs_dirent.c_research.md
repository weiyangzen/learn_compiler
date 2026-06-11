# Research: sources/bpf-next/fs/fs_dirent.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/fs_dirent.c`
- Purpose: tiny helper module converting between on-disk filesystem file-type enums (`FT_*`), dirent dtypes (`DT_*`), and Unix mode-derived dtypes.
- Important symbols: `fs_ftype_to_dtype()`, `fs_umode_to_ftype()`, `fs_umode_to_dtype()`, lookup tables `fs_dtype_by_ftype[]` and `fs_ftype_by_dtype[]`.
- Dependencies/integration: exported GPL symbols for filesystem implementations that store compact file-type codes in directory entries.
- Risks: unsupported/out-of-range values degrade to `DT_UNKNOWN`/`FT_UNKNOWN`; conversion is intentionally lossy for unknown types.
- Study notes: this file is pure translation logic and has no state or locking concerns.
