# Research: sources/bpf-next/fs/xfs/scrub/readdir.h

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/readdir.h`
- Purpose: declares the directory-iteration callback type and exported helpers.
- Important symbols: `typedef xchk_dirent_fn`, `xchk_dir_walk`, `xchk_dir_lookup`, `xchk_dir_trylock_for_pptrs`.
- Dependencies/integration: this is the narrow API surface that many scrubbers consume instead of talking directly to XFS dir code.
- Risks/study notes: callback receives raw `xfs_name`, filetype, and dataptr, so callers are responsible for name validation and semantic interpretation.
