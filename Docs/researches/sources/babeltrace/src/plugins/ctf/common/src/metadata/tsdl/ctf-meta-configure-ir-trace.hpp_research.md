# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-configure-ir-trace.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-configure-ir-trace.hpp`
Small declaration header for `ctf_trace_class_configure_ir_trace()`, depending on `../ctf-ir.hpp` and a forward-declared `bt2c::Logger`. Its role is to expose the trace-to-IR configuration step to the rest of the TSDL metadata pipeline. Study note: the ABI surface is intentionally narrow, taking parsed trace metadata, a mutable IR trace handle, and MIP version as the key policy input.
