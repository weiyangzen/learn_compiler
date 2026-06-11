# Research: sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink.cpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink.cpp`
- Purpose: implements the Babeltrace sink component lifecycle, parameter parsing/validation, MIP support reporting, upstream message consumption, and message-type-specific handling.
- Important symbols: parameter names and validator table `fs_sink_params_descr`; `configure_component()`; `ctf_fs_sink_init/consume/finalize/graph_is_configured/supported_mip_versions`; message handlers for event, packet, stream, and discarded-* messages; `borrow_stream()`.
- Dependencies: Babeltrace component and message iterator APIs, GLib filesystem/hash tables, parameter-validation helpers, `bt2`/`bt2c` wrappers/logging, and all trace/stream translation and writer modules.
- Integration role: this is the plugin entry point and orchestrator. It lazily creates `fs_sink_trace` and `fs_sink_stream` objects as messages arrive and routes runtime state transitions into the lower layers.
- Risks: compatibility policy is intentionally strict for discarded events/packets versus packet clock snapshots and ordering. In error cases it warns that generated traces may be incomplete. Artificial packets for packetless streams are a policy choice, not trace-IR-native behavior.
- Study notes: CTF version and MIP version are tightly coupled here: CTF 1.x requires MIP 0, CTF 2.x requires MIP 1. `create-lttng-index` accepts `auto|always|never`.
