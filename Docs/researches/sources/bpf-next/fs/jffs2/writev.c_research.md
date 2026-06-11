# Research: sources/bpf-next/fs/jffs2/writev.c

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/writev.c`
- Purpose: direct, non-write-buffered flash write helpers that still feed summary collection.
- Important symbols: `jffs2_flash_direct_writev()` and `jffs2_flash_direct_write()`.
- Key behavior: passes writes straight to `mtd_writev()` / `mtd_write()`, but when summary support is active it also records written node metadata via `jffs2_sum_add_kvec()`.
- Dependencies: MTD direct-write APIs, `jffs2_is_writebuffered()`, and the summary subsystem.
- Integration role: lowest-level direct-write backend used either when no write buffering is configured or underneath higher-level wrappers in `os-linux.h`.
- Risks: summary bookkeeping occurs after the write call in `jffs2_flash_direct_write()` but before returning the MTD result; callers must still handle partial/failed writes correctly.
- Study notes: this file is small but important because it explains how summary collection remains active even without NAND-style buffered writes.
