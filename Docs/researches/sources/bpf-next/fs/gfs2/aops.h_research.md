# Research: sources/bpf-next/fs/gfs2/aops.h

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/aops.h`
- Purpose: declares address-space helpers exported from `aops.c`.
- Important symbols/config: `adjust_fs_space`, `gfs2_jdata_writeback`.
- Dependencies/integration: included by block-mapping/truncate code that needs filesystem-space adjustment or explicit jdata writeback entrypoints.
- Risks: minimal; the complexity is in the implementation file.
- Study notes: narrow public surface relative to `aops.c`.
