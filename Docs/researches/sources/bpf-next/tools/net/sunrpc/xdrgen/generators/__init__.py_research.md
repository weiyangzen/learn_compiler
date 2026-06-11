# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/__init__.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/__init__.py`
Base generator utilities and abstract interfaces for xdrgen. Key symbols: `create_jinja2_environment()` choosing template roots and injecting globals from `xdr_ast`/`xdr_parse`, `get_jinja2_template()`, naming helpers (`find_xdr_program_name`, `header_guard_infix`, `kernel_c_type`), plus abstract `Boilerplate` and `SourceGenerator` APIs. Integration role: common substrate shared by all concrete generator modules. Risk: only `"C"` is supported; unsupported languages fail at runtime.
