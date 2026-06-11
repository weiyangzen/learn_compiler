# Research: sources/babeltrace/src/plugins/ctf/fs-src/query.hpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-src/query.hpp`
- Purpose: declares the three filesystem-source query handlers.
- Important symbols: `metadata_info_query()`, `trace_infos_query()`, `support_info_query()`.
- Dependencies/config: only depends on `bt2::Value` wrappers and a forward-declared `bt2c::Logger`.
- Integration role: used by `ctf_fs_query()` dispatch in `fs.cpp`.
- Risks: none visible here; this is a straightforward interface header.
- Study notes: query entry points are value-based and exception-capable, matching the surrounding C++ wrapper style.
