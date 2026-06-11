# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/definitions.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/definitions.py`
CLI subcommand emitting header definitions and maxsize macros. It extends the declarations flow by handling constants and passthrough definitions, then calling `emit_header_maxsize()` after type definitions. Integration role: builds the concrete generated header contents consumed by kernel/user code. Risk: constant/passthru coverage exists only here, so frontends are intentionally asymmetric.
