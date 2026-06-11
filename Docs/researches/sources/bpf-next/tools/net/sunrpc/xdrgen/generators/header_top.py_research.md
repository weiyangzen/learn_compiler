# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/header_top.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/header_top.py`
Boilerplate generator for opening header guards and file metadata comments. It renders declaration/definition header templates with the source filename and filesystem mtime. Integration role: common preamble for generated headers. Risk: output is intentionally non-reproducible because it embeds `os.path.getmtime()`/`time.ctime()`.
