# Research: sources/bpf-next/fs/xfs/scrub/xfblob.c

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/xfblob.c`
- Purpose: variable-length blob storage on top of `xfile`, returning opaque cookies for later retrieval.
- Important symbols: `struct xb_key` stores magic, payload size, and self-offset; `xfblob_create` initializes backing storage and starts allocation at `PAGE_SIZE`; `xfblob_store` appends header plus payload and returns the cookie; `xfblob_load` validates the header before loading; `xfblob_free` discards the header+payload range; `xfblob_truncate` resets storage.
- Dependencies: `xfile` load/store/discard/bytes helpers.
- Integration role: companion to `xfarray` for repair flows that need pageable variable-sized data instead of fixed records.
- Risks: free is sparse discard only, not compaction or reuse; cookie validation is structural but still assumes the xfile contents are intact; the store error path discards only the header region, so it assumes failed payload writes do not require broader cleanup.
- Study notes: starting cookies at `PAGE_SIZE` avoids low offsets and makes “uninitialized/zero” cookies less likely to look valid.
