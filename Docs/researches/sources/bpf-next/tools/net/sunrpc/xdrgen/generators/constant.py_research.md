# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/constant.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/constant.py`
Concrete generator for XDR constants. It loads the `constants` template environment and implements only `emit_definition()` to render `definition.j2` with constant name/value. Integration role: header-definition emission path only. Study note: constants do not participate in decoder/encoder generation here.
