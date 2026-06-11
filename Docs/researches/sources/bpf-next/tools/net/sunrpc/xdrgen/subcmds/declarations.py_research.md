# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/declarations.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/declarations.py`
CLI subcommand that parses an XDR spec and emits declaration headers. Flow: configure annotation, parse with `xdr_parser()` and custom error handler, transform to AST, emit header top, walk definitions choosing a generator by node type, then emit header bottom. Integration role: one of the main user-facing frontends. Risk: generator selection is manual `isinstance` dispatch, so new AST node types need explicit wiring.
