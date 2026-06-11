# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/lint.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/subcmds/lint.py`
Minimal parse/transform validator for XDR specs. It runs the same parser and AST transform as generation commands but emits nothing, returning nonzero on syntax or semantic errors. Integration role: cheap validation mode for specs and CI. Study note: logging level is DEBUG here, unlike the generation subcommands.
