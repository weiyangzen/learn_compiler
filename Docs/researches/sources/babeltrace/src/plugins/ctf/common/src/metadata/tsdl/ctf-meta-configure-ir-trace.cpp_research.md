# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-configure-ir-trace.cpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-configure-ir-trace.cpp`
Implements `ctf_trace_class_configure_ir_trace()`, which copies parsed trace metadata from `ctf::src::TraceCls` into a Babeltrace IR `bt2::Trace`. It conditionally sets namespace/name for MIP >= 1, maps `uid()` to UUID for MIP 0 versus `uid` for MIP >= 1, and transfers environment entries while coercing unsigned integers to signed IR values with overflow checks and warning logs. Integration-wise this is the final bridge from parsed CTF metadata to runtime IR trace configuration; the main risk is silent loss of oversized unsigned environment values and hard abort on unexpected value types.
