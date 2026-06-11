# Research: sources/bpf-next/fs/gfs2/lops.c

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/lops.c`
- Purpose: Implements log operation families for metadata buffers, journaled data buffers, and revokes, plus low-level log bio write/read helpers and journal-head scanning.
- Important symbols/configuration: pin/unpin path `gfs2_pin`, `gfs2_unpin`; log write helpers `gfs2_log_write`, `gfs2_log_submit_write`, `gfs2_log_bmap`; journal scan `gfs2_find_jhead`; descriptor construction `gfs2_get_log_desc`; operation tables `gfs2_buf_lops`, `gfs2_revoke_lops`, `gfs2_databuf_lops`, exported via `gfs2_log_ops[]`.
- Dependencies: buffer/pagecache APIs, bio APIs, mempool `gfs2_page_pool`, metadata helpers, revoke/recovery helpers, and transaction/AIL state from `log.c`.
- Integration role: This is the serialization layer between in-core transaction lists and the on-disk journal format. `log.c` delegates pre/post-commit work here, and recovery code delegates descriptor replay here.
- Risks: The escaping logic for journaled data is delicate; incorrect `GFS2_MAGIC` escape/unescape handling would corrupt replay. There is a suspicious local copy in `gfs2_before_commit` escape path that must preserve the original block bytes exactly. Bio chaining and folio lifetime handling in `gfs2_find_jhead` are also concurrency-sensitive.
- Study notes: `gfs2_before_commit` explains journal record layout well: descriptor blocks first, then referenced payload blocks. `gfs2_log_ops[]` ordering controls both commit emission and replay scanning behavior.
