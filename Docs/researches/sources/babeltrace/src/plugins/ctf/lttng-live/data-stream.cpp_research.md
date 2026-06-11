# Research: sources/babeltrace/src/plugins/ctf/lttng-live/data-stream.cpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/lttng-live/data-stream.cpp`
- Purpose: implements the live-stream `Medium` and stream-iterator bootstrap for the `src.ctf.lttng-live` source.
- Important symbols: `ctf::src::live::CtfLiveMedium::buf()`, `lttng_live_stream_iterator_create_msg_iter()`, `lttng_live_stream_iterator_create()`, `lttng_live_stream_iterator_set_stream_class()`, `lttng_live_stream_iterator::~lttng_live_stream_iterator()`.
- Dependencies/config: uses `readPktProps()` against a temporary live medium to discover the stream class and optional stream instance ID, then instantiates `ctf::src::MsgIter` with a second medium for actual reads.
- Integration role: this mirrors the filesystem plugin’s `Medium`, but sources bytes from relayd through `lttng_live_get_stream_bytes()` and live packet-index state instead of local mmap.
- Risks: `buf()` assumes requests advance monotonically within the current packet and throws `TryAgain` exactly at packet end to force the outer state machine to fetch the next packet index; partial packet fetches are capped by `max_query_size`, so higher layers must tolerate segmented reads.
- Study notes: live streams without embedded stream IDs fall back to `viewer_stream_id`, preserving uniqueness within a viewer session.
