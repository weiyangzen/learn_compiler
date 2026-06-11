# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/header_bottom.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/header_bottom.py`
Boilerplate generator for closing header guards in declaration/definition outputs. It renders the same logical infix via `header_guard_infix(filename)` and leaves source generation empty. Integration role: paired footer with `header_top.py`. Study note: imports `os.path`/`time` are unused here.
