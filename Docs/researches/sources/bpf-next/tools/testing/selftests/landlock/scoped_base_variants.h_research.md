# Research: sources/bpf-next/tools/testing/selftests/landlock/scoped_base_variants.h

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/scoped_base_variants.h`
- Purpose: reusable fixture-variant matrix for two-process scoped tests.
- Key symbols: `FIXTURE_VARIANT(scoped_domains)` with `domain_both`, `domain_parent`, `domain_child`; eight `FIXTURE_VARIANT_ADD` cases encode no domain, inherited domain, parent-only, child-only, sibling, nested, and forked topologies.
- Dependencies: intended for kselftest harness macros and included directly into multiple C tests.
- Integration role: centralizes expected parent/child domain relationships so ptrace, signal, and abstract-socket tests share identical topology coverage.
- Risks/study notes: purely declarative, but semantics are encoded in comments/ASCII diagrams; readers should treat this as the source of truth for “who is isolated from whom.”
