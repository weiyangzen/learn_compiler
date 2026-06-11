# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/source_top.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/source_top.py`
Source-file preamble generator. It computes a program name from AST/directives, selects a peer-specific template (`server.j2` or `client.j2`), and emits source boilerplate with filename and mtime. Integration role: common preamble for generated C source. Risk: same reproducibility issue as header_top.
