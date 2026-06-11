# Research: sources/bpf-next/fs/gfs2/meta_io.c

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/meta_io.c`
- Purpose: Metadata buffer and folio I/O layer, including metadata address-space writeback, block lookup/creation, synchronous metadata reads, journal wipe helpers, and metadata readahead.
- Important symbols/configuration: address-space ops `gfs2_meta_aops`, `gfs2_rgrp_aops`; buffer access `gfs2_getbuf`, `gfs2_meta_new`; read path `gfs2_meta_read`, `gfs2_meta_wait`, `gfs2_meta_buffer`; cleanup `gfs2_journal_wipe`, `gfs2_remove_from_journal`; readahead `gfs2_meta_ra`.
- Dependencies: GFS2 glock address spaces, block mapping, transaction/log removal helpers, folio/buffer-head APIs, and tuning via `gt_max_readahead`.
- Integration role: Provides the common metadata block abstraction used by recovery, quota, journal replay, and normal metadata mutation paths. It is also how deleted journaled buffers are scrubbed from in-memory tracking.
- Risks: Locking spans folio locks, buffer locks, `sd_log_lock`, and `sd_ail_lock`; ordering mistakes would deadlock. `gfs2_journal_wipe` and `gfs2_ail1_wipe` directly mutate journal-tracking structures and must stay synchronized with log state invariants.
- Study notes: `gfs2_getbuf` explains how filesystem block numbers map onto per-glock or global metadata address spaces. The metadata read path intentionally bypasses normal file data behavior and works directly with buffer heads.
