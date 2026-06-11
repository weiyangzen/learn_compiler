# Research: sources/babeltrace/src/plugins/ctf/lttng-live/lttng-viewer-abi.hpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/lttng-live/lttng-viewer-abi.hpp`
- Purpose: declares the on-wire ABI for the LTTng live viewer protocol: commands, status codes, limits, and packed request/response structs.
- Important symbols: enums such as `lttng_viewer_command`, `lttng_viewer_next_index_return_code`, `lttng_viewer_get_packet_return_code`, `lttng_viewer_new_streams_return_code`, `lttng_live_trace_format`; packed structs like `lttng_viewer_cmd`, `lttng_viewer_connect`, `lttng_viewer_index`, `lttng_viewer_trace_packet`, and metadata/session/stream descriptors.
- Dependencies/config: uses `__packed__` layout annotations and fixed-size integer fields, so this file is ABI-critical. Path/name length constants also constrain protocol payload parsing.
- Integration role: live networking code elsewhere must serialize/deserialize exactly these layouts; higher-level state machines in `lttng-live.cpp` interpret the enum values declared here.
- Risks: any layout drift would break protocol compatibility. Variable-length trailing payload structs (`char ...[]`) require careful bounds handling in implementation code not shown here.
- Study notes: `LTTNG_VIEWER_FLAG_NEW_METADATA` and `LTTNG_VIEWER_FLAG_NEW_STREAM` are especially important because they trigger metadata/stream refresh paths in the live iterator.
