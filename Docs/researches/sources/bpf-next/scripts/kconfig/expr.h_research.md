# Research: sources/bpf-next/scripts/kconfig/expr.h

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/expr.h`
Purpose: public data-model header for Kconfig expressions, symbols, properties, menus, tristate logic, and related flags/macros. Important declarations include `enum expr_type`, `struct expr`, `struct symbol`, `struct property`, `struct menu`, `SYMBOL_*` flags, and API prototypes for expression operations and menu/symbol traversal. Dependencies are standard headers plus `list_types.h`; integration role is the shared ABI between parser, evaluator, and frontends. Risks/study notes: the structures are large and highly interconnected, so field semantics like `curr`, `def[]`, `visible`, `dir_dep`, `rev_dep`, and `choice_members` need to be read together with implementation files rather than in isolation.
