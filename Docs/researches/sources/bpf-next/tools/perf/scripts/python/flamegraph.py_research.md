# Research: sources/bpf-next/tools/perf/scripts/python/flamegraph.py

Source group: `group-004536-a0b7198185a4`
Grouped report: `Docs/researches/groups/group-004536-a0b7198185a4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/flamegraph.py`
- Purpose: convert perf sample events into a flame graph tree and emit either JSON or self-contained HTML that loads `d3-flame-graph`.
- Important symbols/config: `Node` encodes flame graph tree nodes as `{n,l,v,c}`; `FlameGraphCLI` owns filtering (`--event`), stack construction, template handling, header extraction, and output selection. CLI options include `--format`, `--output`, `--template`, `--colorscheme`, `--allow-download`.
- Dependencies: `argparse`, `json`, `subprocess` (`perf report --header-only`), `urllib.request`, `hashlib`, and a remote/local HTML template for the viewer.
- Integration role: exports `process_event = cli.process_event` and `trace_end = cli.trace_end`, matching perf’s Python callback contract. It works with either callchains or single symbol samples.
- Risks: missing-template flows can become interactive (`input()` prompts), which is bad for noninteractive automation. Template download trusts remote content except for a hard-coded MD5 on the default CDN asset. Node merging keys only on frame name, not `(name, libtype)` or DSO, so same-named frames can collapse.
- Study notes: root children are per `comm` or kernel task bucket; kernel/user classification uses `pid == 0` at the process level and DSO heuristics for frames. Internal node `value` fields are not incremented during traversal, so rendering relies on the consumer handling child aggregation.
