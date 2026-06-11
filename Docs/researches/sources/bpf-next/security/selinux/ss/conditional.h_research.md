# Research: sources/bpf-next/security/selinux/ss/conditional.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/conditional.h`
Purpose: public internal definitions for conditional policy expressions, conditional rule lists, and supporting APIs.

Important symbols/configuration: defines expression operators `COND_BOOL` through `COND_NEQ`, `COND_EXPR_MAXDEPTH`, `struct cond_expr`, `cond_av_list`, and `cond_node`; exposes init/destroy/read/write/evaluate/duplication functions and decision-merging helpers.

Dependencies/integration: bridges generic policydb/symtab/avtab types with the UAPI-ish include `../include/conditional.h`; included by conditional policy parser/runtime code.

Risks/study notes: the structures directly model on-disk policy conditionals and runtime enabled-state toggling, so layout and semantics are tightly coupled to parser and evaluator behavior.
