# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/pointer.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/pointer.py`
Generator for XDR “pointer” types, represented as self-referential optional-data structs. It dispatches field-by-field across declaration/definition/decoder/encoder/maxsize emission for basic, opaque, string, array, and optional-data members, using templates keyed by each field’s `template` and type metadata. Integration role: one of the main structured type emitters used by headers and source subcommands. Risks/study notes: many `isinstance` branches duplicate logic with `struct.py`, and generation intentionally skips the final self-pointer sentinel field (`fields[0:-1]`).
