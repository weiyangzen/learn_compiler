# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/xdr_ast.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/xdr_ast.py`
Core AST and semantic-width model for xdrgen. Important content: global mutable directive/type registries (`big_endian`, `excluded_apis`, `header_name`, `public_apis`, `structs`, `pass_by_reference`, `constants`, `symbolic_widths`, `max_widths`), dataclass AST nodes for every XDR construct, width computation methods, `ParseToAst` transformer, and passthrough merging in `transform_parse_tree()`. Integration role: semantic backbone feeding every generator and parser frontend. Risks/study notes: globals are process-wide and not reset per parse, union `symbolic_width()` can reference `width` before assignment if there are no arms/default, and many later behaviors depend on side effects performed in `__post_init__`.
