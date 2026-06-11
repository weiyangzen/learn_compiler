# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/lttng_live_server.py

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/lttng_live_server.py`
Purpose: a Python mock LTTng-live relay used by tests, covering protocol decode/encode, trace/index/metadata modeling, session state, and a single-client TCP server/process wrapper. Important symbols: `_LttngLiveViewerProtocolCodec`, `LttngTrace`, `LttngTracingSessionDescriptor`, `_LttngLiveViewerSession`, `LttngLiveServer`, `LttngLiveServerProcess`, plus JSON-driven helpers like `_split_metadata_sections()` and `_session_descriptors_from_path()`. Dependencies/integration: uses `tjson` for typed config parsing, raw `struct` layouts for protocol ABI, filesystem trace/index files, and `multiprocessing` for background test servers. Risks/study notes: protocol behavior is version-sensitive (`server_minor_version` gates v2.4 vs v2.15 session-info encoding); delayed-stream support is subtle, and `_get_stream_infos_ready_for_announcement()` appears to ignore a caller-supplied current timestamp, while `get_new_stream_infos` is not scoped by `cmd.tracing_session_id`, so this file is the main place to inspect for timing/order bugs.
