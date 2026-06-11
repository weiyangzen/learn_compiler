# Research: sources/babeltrace/src/ctf-writer/stream.h

Source group: `group-000021-ab72fe085771`
Grouped report: `Docs/researches/groups/group-000021-ab72fe085771_research.md`

## `sources/babeltrace/src/ctf-writer/stream.h`
- Purpose: declares common stream state and the writer-specific `bt_ctf_stream` structure.
- Important symbols: `struct bt_ctf_stream_common` with base/id/class/name; inline accessors `bt_ctf_stream_common_borrow_class`, `...get_name`, `...get_id`; writer-side `struct bt_ctf_stream` with packet header/context fields, pending `events`, `ctfser`, flush count, discarded-events count, and `last_ts_end`.
- Dependencies and role: pulls in object/assert/precondition helpers and `ctfser`; used by `stream.c` as the internal instance layout.
- Risks/study notes: `last_ts_end` is persistent packet-to-packet state used by timestamp auto-population. `events` only tracks the current packet; `bt_ctf_stream_flush()` clears it after serialization.
