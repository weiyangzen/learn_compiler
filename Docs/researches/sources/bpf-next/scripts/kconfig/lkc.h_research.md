# Research: sources/bpf-next/scripts/kconfig/lkc.h

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/lkc.h`
Purpose: central umbrella header for Kconfig consumers. Important items are the dynamic `CONFIG_` prefix macro/function, declarations for parser/file helpers, `struct gstr` string builder utilities, menu APIs, symbol APIs, and lightweight helpers like `xfwrite()`, `sym_get_tristate_value()`, `sym_is_choice()`, and `sym_has_value()`. Dependencies include `expr.h` and `lkc_proto.h`. Integration role: frontends and core files include this to work against the shared Kconfig engine. Risks/study notes: redefining `CONFIG_` as a function-like runtime lookup is unusual and can surprise code expecting a compile-time literal.
