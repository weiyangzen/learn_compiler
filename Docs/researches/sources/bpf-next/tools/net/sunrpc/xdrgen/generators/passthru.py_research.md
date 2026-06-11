# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/passthru.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/passthru.py`
Generator for verbatim passthrough lines from XDR input. `emit_definition()` and `emit_decoder()` both render raw content using different templates; there is no encoder path. Integration role: preserves custom source/header fragments in generated output. Risk: passthrough content bypasses structural safety and can inject arbitrary code.
