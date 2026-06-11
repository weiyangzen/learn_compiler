# Research: sources/babeltrace/src/plugins/ctf/lttng-live/data-stream.hpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/lttng-live/data-stream.hpp`
- Purpose: declares the live-stream medium and stream-iterator creation helpers.
- Important symbols: `ctf::src::live::CtfLiveMedium`, `lttng_live_stream_iterator_create()`, `lttng_live_stream_iterator_create_msg_iter()`.
- Dependencies/config: `CtfLiveMedium` derives from the shared `ctf::src::Medium` interface and holds a reference to `lttng_live_stream_iterator`.
- Integration role: provides the byte-source abstraction consumed by the generic CTF message iterator in live mode.
- Risks: `_mLiveStreamIter` is a reference, so this medium’s lifetime must remain strictly nested within its stream iterator’s lifetime.
- Study notes: `_mCurPktBegOffsetInStream` tracks logical stream progress across multiple relay packets, echoing the filesystem medium’s use of `offsetInStream`.
