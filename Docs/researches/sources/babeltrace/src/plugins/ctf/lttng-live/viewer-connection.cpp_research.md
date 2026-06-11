# Research: sources/babeltrace/src/plugins/ctf/lttng-live/viewer-connection.cpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/ctf/lttng-live/viewer-connection.cpp`
- Purpose: implements the LTTng live relay control-plane client for the `ctf.lttng-live` source, covering URL parsing, TCP connect/handshake, session discovery, attach/detach, metadata fetch, index fetch, packet fetch, and new-stream polling.
- Important symbols/config: `lttng_live_recv()`/`lttng_live_send()` do full-buffer socket I/O with interruption-aware cancellation; `LTTNG_LIVE_MAJOR`/`LTTNG_LIVE_MINOR_15` negotiate protocol version; `LttngViewerSession` abstracts ABI differences between viewer protocol v2.4 and v2.15, including variable-length hostname/session names and trace format.
- Dependencies/integration: depends on `lttng-viewer-abi.hpp` wire structs, `data-stream.hpp`/`metadata.hpp` constructors, and `lttng-live.hpp` iterator/session state; returns Babeltrace C++ values in `live_viewer_connection_list_sessions()` and drives iterator/session state transitions (`attached`, `new_streams_needed`, metadata-needed flags, stream quiescent/EOF states).
- Risks/study notes: heavy reliance on exact ABI layout and endian conversion; `gethostbyname()` and `sockaddr_in` make this IPv4-only and non-reentrant; receive buffers for v2.15 session names/hostnames are overprovisioned with a fixed `+1024` margin rather than validated against protocol lengths; socket operations have no timeout path, so correctness depends on relay behavior and external cancellation.
