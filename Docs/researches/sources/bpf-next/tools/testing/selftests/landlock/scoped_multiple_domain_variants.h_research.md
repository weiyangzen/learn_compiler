# Research: sources/bpf-next/tools/testing/selftests/landlock/scoped_multiple_domain_variants.h

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/scoped_multiple_domain_variants.h`
- Purpose: reusable three-process variant matrix for scoped-vs-unscoped interaction tests.
- Key symbols: `enum sandbox_type { NO_SANDBOX, SCOPE_SANDBOX, OTHER_SANDBOX }`; fixture stores domain state at all, parent, children, child, and grandchild levels.
- Configuration: variants encode whether scoped behavior should deny grandchild->parent, while “other” domains act as control cases proving only scoped domains trigger these socket restrictions.
- Integration role: drives `scoped_vs_unscoped.unix_scoping` with more nuanced ancestry than the simpler two-process matrix.
- Risks/study notes: names like `domain_all` and `domain_children` are topology controls, not permissions; comments are essential to interpret expected allow/deny outcomes.
