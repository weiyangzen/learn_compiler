# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/struct.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/struct.py`
Generator for XDR structs, parallel to `pointer.py` but using all fields. Important functions emit declarations, field definitions, decoders, encoders, and maxsize macros based on field subclasses and Jinja templates. Integration role: central structured-record codegen path. Risk/study note: heavily repetitive branching means new field kinds must be added in several places consistently.
