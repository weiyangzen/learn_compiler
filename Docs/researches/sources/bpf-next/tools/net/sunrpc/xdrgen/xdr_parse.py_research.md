# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/xdr_parse.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/xdr_parse.py`
Shared parsing/error-reporting layer built on Lark. Key configuration toggles are global `annotate` and `enum_validation`; `make_error_handler()` formats precise parse errors with expected tokens/caret display, `handle_transform_error()` formats semantic/transform errors, and `xdr_parser()` loads `grammars/xdr.lark` with strict LALR/contextual settings. Integration role: single parser entrypoint used by all subcommands and generators via globals. Risk: global flags make parser behavior stateful across multiple invocations in one process.
