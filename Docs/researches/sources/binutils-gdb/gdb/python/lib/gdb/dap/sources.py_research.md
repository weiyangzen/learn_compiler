# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/sources.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/sources.py`
- Purpose: normalizes DAP `Source` objects, tracks synthetic `sourceReference` IDs, and implements `loadedSources` and `source`.
- Important symbols/config: `make_source` caches by full path and allocates `sourceReference` only when `os.path.exists(fullname)` is false; `decode_source` resolves either `path` or previously issued `sourceReference`.
- Dependencies/integration/risks: depends on MI `-file-list-exec-source-files` and local filesystem reads; source references are only issued for missing/unavailable paths, and `source()` reads the decoded file directly without explicit encoding handling.
