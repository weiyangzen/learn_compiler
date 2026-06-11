# Research: sources/babeltrace/src/plugins/ctf/common/lttng-index.hpp

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/plugins/ctf/common/lttng-index.hpp`
Defines packed on-disk structs for LTTng CTF packet index files: `ctf_packet_index_file_hdr` and `ctf_packet_index`, plus format constants and the legacy `CTF_INDEX_1_0_SIZE` boundary. Comments state all integer fields are big-endian, so consumers must endian-swap elsewhere; `__packed__` makes layout ABI-sensitive. Integration note: this header is binary-tooling critical because it codifies the exact index-file wire format, including the 1.0/1.1 field boundary at `stream_instance_id`.
