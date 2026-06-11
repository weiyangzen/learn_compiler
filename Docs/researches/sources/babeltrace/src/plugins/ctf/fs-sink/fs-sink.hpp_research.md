# Research: sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink.hpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink.hpp`
- Purpose: defines component-wide configuration/state and declares exported sink callbacks.
- Important symbols: `enum fs_sink_lttng_index_mode`; `struct fs_sink_comp` fields for `output_dir_path`, `assume_single_trace`, ignored discarded-message flags, `create_lttng_index`, `quiet`, `ctf_version`, `traces`, and `upstream_iter`; callback declarations.
- Dependencies: Babeltrace sink component types, GLib, and `bt2c::Logger`.
- Integration role: shared state container passed through initialization, consume, graph-configured, and teardown paths; also consulted by translators and per-trace logic.
- Risks: `ctf_version` is a simple integer flag propagated widely, so unsupported combinations are guarded centrally in `fs-sink.cpp`.
- Study notes: comments document the key behavioral modes clearly; this header is the smallest high-level map of sink policy.
