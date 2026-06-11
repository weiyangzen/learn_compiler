# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/union.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/union.py`
Generator for XDR unions with special handling for boolean discriminants and big-endian discriminants. It emits union struct layouts, switch/case or if-based decoders/encoders, default arms, and maxsize macros; string arms are normalized to `char *`. Integration role: most control-flow-heavy type generator in xdrgen. Risks/study notes: union width logic assumes at least one arm width path and boolean unions use a completely different template flow, so template consistency matters.
