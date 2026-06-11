# Research: sources/binutils-gdb/gdb/filename-seen-cache.h

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/filename-seen-cache.h`
- Purpose: tiny non-owning cache for deduplicating file names already encountered by GDB code.
- Key symbols: `filename_seen_cache::seen` inserts `const char *` and returns `true` if it was already present; `clear` resets state; copy/assign is disabled.
- Dependencies: `gdb::unordered_set`, plus `filename_hash`/`filename_eq` from `filenames.h`, so equality is path-semantic rather than raw pointer identity.
- Integration role: reusable helper where callers stream filenames and only need first-seen/seen-before behavior.
- Risk/study note: storage is non-owning; lifetime of `file` strings must outlive cache usage or the set will hold dangling pointers.
