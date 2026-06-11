# Research: sources/babeltrace/src/plugins/ctf/lttng-live/viewer-connection.hpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/ctf/lttng-live/viewer-connection.hpp`
- Purpose: declares the live viewer connection object and the public control/data APIs used by the LTTng live source.
- Important symbols/config: `live_viewer_connection` stores parsed URL pieces, socket, negotiated protocol version, `in_query` mode, and a weak `lttng_live_msg_iter *`; status enums normalize relay outcomes (`OK`, `ERROR`, `INTERRUPTED`) plus metadata/stream-byte result enums mapped onto Babeltrace function statuses.
- Dependencies/integration: uses `BT_SOCKET`, GLib-managed strings (`bt2c::GStringUP`), Babeltrace C++ value wrappers, and the iterator/session code declared elsewhere.
- Risks/study notes: this header exposes raw state rather than a narrow interface, so callers can couple to protocol/version internals; `packet_index` is the local decoded index format used after converting wire `lttng_viewer_index` replies.
