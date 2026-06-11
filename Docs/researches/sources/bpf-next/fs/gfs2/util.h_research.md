# Research: sources/bpf-next/fs/gfs2/util.h

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/util.h`
- Purpose: logging/assertion/metadata-check macro layer and shared utility declarations.
- Important symbols/config: `fs_*` logging macros, `gfs2_assert*`, `gfs2_consist*`, `gfs2_meta_check()/gfs2_metatype_check()`, `gfs2_withdrawn()`, `gfs2_tune_get()`, and extern cache/workqueue declarations.
- Dependencies/integration/risk/study notes: this header embeds policy: some failures only warn, others withdraw, panic, or `BUG`; metadata validation helpers are on-disk structure guards used before many buffer mutations.
