# Research: sources/babeltrace/src/plugins/ctf/fs-src/fs.cpp

Source group: `group-000034-20fe625a5162`
Grouped report: `Docs/researches/groups/group-000034-20fe625a5162_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-src/fs.cpp`
- Purpose: main implementation of the `src.ctf.fs` source component. It parses parameters, loads metadata, discovers stream files, groups/merges streams, applies tracer-specific index fixups, creates IR streams and output ports, and drives message iterator lifecycle/query entry points.
- Important symbols: iterator entry points `ctf_fs_iterator_init/next/seek_beginning/finalize`, component entry points `ctf_fs_init/finalize/query/get_supported_mip_versions`, trace construction `ctf_fs_component_create_ctf_fs_trace()`, grouping helpers `add_ds_file_to_ds_file_group()`, `create_ds_file_groups()`, merge helpers, and bug-fix pipeline `fix_packet_index_tracer_bugs()`.
- Dependencies/config: depends on metadata parsing (`parseMetadataStream`, `ctf_trace_class_configure_ir_trace`), packet property reads (`readPktProps`), file indexing from `data-stream-file.cpp`, parameter validation tables (`fs_params_entries_descr`), and Babeltrace IR/message iterator APIs.
- Integration role: this is the coordinator for the filesystem plugin. It assembles `ctf_fs_trace`, `ctf_fs_ds_file_group`, and `fs::Medium` into `ctf::src::MsgIter`, then exposes one output port per logical stream.
- Risks: stream grouping behavior changes based on presence of stream ID and beginning timestamp; duplicate elimination in merged indexes compares only packet size/timestamps/sequence number, not file path or offsets; several tracer bug workarounds decode packets again, which is correct but potentially expensive and sensitive to malformed data.
- Study notes: determinism is a recurring theme. Paths are sorted, data stream groups are later sorted by first file path, and port names are constructed from trace identity plus stream identifiers to keep output stable across runs.
