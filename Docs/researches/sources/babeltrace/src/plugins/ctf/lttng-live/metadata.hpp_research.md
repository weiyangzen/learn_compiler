# Research: sources/babeltrace/src/plugins/ctf/lttng-live/metadata.hpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/lttng-live/metadata.hpp`
- Purpose: declares the live metadata helper API.
- Important symbols: `lttng_live_metadata_create_stream()`, `lttng_live_metadata_update()`.
- Dependencies/config: depends only on `lttng-live.hpp`.
- Integration role: used by live session/stream discovery and by the live iterator’s metadata refresh loop.
- Risks: none visible in the interface itself.
- Study notes: the narrow API reflects the design: stream discovery creates the metadata stream object once, then runtime repeatedly calls `lttng_live_metadata_update()` as relay flags indicate new metadata.
