# Research: sources/babeltrace/src/plugins/ctf/lttng-live/metadata.cpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/lttng-live/metadata.cpp`
- Purpose: implements live metadata acquisition and incremental parsing for a live trace.
- Important symbols: `stream_classes_all_have_default_clock_class()`, `borrow_any_clock_class()`, `lttng_live_metadata_update()`, `lttng_live_metadata_create_stream()`.
- Dependencies/config: uses `lttng_live_get_one_metadata_packet()` to accumulate raw metadata, then `lttng_live_metadata::parseSection()` and `ctf_trace_class_configure_ir_trace()` to build/configure the IR trace when enough metadata exists.
- Integration role: this is the gate that turns relay metadata into a usable `TraceCls`/`Trace` for stream iterators. Data streams cannot be decoded until this path succeeds.
- Risks: if no metadata object exists and the session is closed, the trace ends permanently; if stream classes lack default clock classes, live decoding fails because inactivity messages need some clock class. Metadata state transitions among `NEEDED`, `NOT_NEEDED`, and `CLOSED` are central to correctness.
- Study notes: `metadataBuf.empty()` is not always an error. Once a trace already exists, an empty update simply means “no new metadata” and flips the state back to `NOT_NEEDED`.
