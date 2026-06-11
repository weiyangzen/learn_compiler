# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/program.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/program.py`
Generator for RPC program procedure constants and wrapper encode/decode declarations. It emits per-version procedure-number macros, deduplicated argument/result declaration helpers, peer-specific decoder/encoder helpers, and a max-argument-size macro using `max_widths`. Integration role: RPC-layer bridge between pure XDR types and client/server call framing. Risk: excluded procedures are filtered by global `excluded_apis`, and maxsize logic silently skips unknown argument widths.
