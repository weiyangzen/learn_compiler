# Research: sources/bpf-next/sound/pci/asihpi/hpifunc.c

Source group: `group-004237-8299717f6dc6`
Grouped report: `Docs/researches/groups/group-004237-8299717f6dc6_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpifunc.c`
- Purpose: high-level HPI client wrapper layer; converts user-facing helper calls into `struct hpi_message` / `struct hpi_response` transactions via `hpi_send_recv()`, and packs adapter/object indexes into 32-bit handles.
- Important symbols: `struct hpi_handle` bitfield layout, `hpi_indexes_to_handle()`, `hpi_handle_indexes()`, `hpi_format_create()`, `hpi_stream_estimate_buffer_size()`, and a large family of `hpi_*` wrappers for subsystem, adapter, stream, mixer, and control objects.
- Dependencies/integration: depends on `hpi_internal.h` message/response layouts, constants like `HPI_OBJ_*` / `HPI_*`, and `hpimsginit.h` for request initialization; this is the main API surface consumed by ALSA/kernel callers and by ioctl paths through `hpi_send_recv()`.
- Risks: many wrappers write output pointers unconditionally; handle packing relies on compiler bitfield layout matching the protocol; several copy/paste-looking issues are visible, especially `hpi_instream_group_get_map()` using `HPI_ISTREAM_HOSTBUFFER_FREE`, `hpi_tuner_query_gain()` querying `HPI_TUNER_BAND`, and `hpi_mixer_get_control_by_index()` storing `hr.u.m.control_index` into `pw_control_type`.
- Study notes: most functions are thin and repetitive, so focus on the helper primitives (`hpi_control_param_*`, handle conversion, format conversion) and then spot-check object-specific wrappers for message function IDs and field packing.
