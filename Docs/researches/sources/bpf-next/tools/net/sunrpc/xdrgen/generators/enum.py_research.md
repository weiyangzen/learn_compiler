# Research: sources/bpf-next/tools/net/sunrpc/xdrgen/generators/enum.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/net/sunrpc/xdrgen/generators/enum.py`
Generator for XDR enums across declarations, definitions, decoders, encoders, and maxsize macros. Important configuration comes from global AST/parser state: `public_apis` gates declaration emission, `big_endian` selects alternate templates, `get_xdr_enum_validation()` controls decoder validation logic, and `get_header_name()` names maxsize macros. Integration role: enum-specific codegen layer. Risk: behavior depends on mutable global directive state populated during AST transform.
