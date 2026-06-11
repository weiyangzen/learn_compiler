# Research: sources/bpf-next/security/selinux/ss/constraint.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/constraint.h`
Purpose: data model for SELinux constraint expressions and constraint lists used to impose extra checks beyond TE/RBAC grants.

Important symbols/configuration: `constraint_expr` supports boolean composition (`NOT/AND/OR`), attribute-vs-attribute or attribute-vs-name comparisons, attribute selectors such as `CEXPR_USER/ROLE/TYPE/TARGET/XTARGET` and MLS level-comparison flags, and operators `EQ/NEQ/DOM/DOMBY/INCOMP`; `constraint_node` binds expressions to permission bitmasks.

Dependencies/integration: depends on `ebitmap` and a forward-declared `type_set`; it is a structural header consumed by constraint parsing/evaluation code elsewhere.

Risks/study notes: `CEXPR_MAXDEPTH` is small, suggesting bounded evaluation complexity; the mixed role/type/user/MLS semantics make this area easy to misread without the evaluator.
