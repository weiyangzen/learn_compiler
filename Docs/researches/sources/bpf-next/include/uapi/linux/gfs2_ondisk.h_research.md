# Research: sources/bpf-next/include/uapi/linux/gfs2_ondisk.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/gfs2_ondisk.h`
Purpose: On-disk format definitions for GFS2 metadata, journal records, directories, quotas, and extended attributes.
Important symbols: Global constants (`GFS2_MAGIC`, format and metatype IDs), endian-tagged structs like `gfs2_meta_header`, `gfs2_sb`, `gfs2_rgrp`, `gfs2_dinode`, `gfs2_dirent`, `gfs2_leaf`, `gfs2_ea_header`, `gfs2_log_header`, and many flag sets (`GFS2_DIF_*`, `GFS2_LOG_HEAD_*`, `IFA`-style EA/log flags).
Dependencies/integration: Includes `<linux/types.h>` only; this is consumed by kernel filesystem code and userspace fsck/debugging tools that parse raw disk blocks.
Risks/study notes: Almost every field is big-endian (`__be*`), so naive host-endian access is wrong. Comments show compatibility baggage from gfs1 and versioned log headers, so readers/writers must preserve old-layout semantics and reserved fields.
