# Research: sources/bpf-next/tools/testing/selftests/landlock/scoped_common.h

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/scoped_common.h`
- Purpose: single helper for creating a scoped Landlock domain inside tests.
- Key symbols: `create_scoped_domain(_metadata, scope)` creates a ruleset with `.scoped = scope`, enforces it via `enforce_ruleset()`, then closes the FD.
- Dependencies: `struct __test_metadata`, `landlock_ruleset_attr`, `enforce_ruleset()`, `ASSERT_LE`, `TH_LOG`.
- Integration role: keeps scoped-domain creation consistent across signal and abstract-UNIX tests.
- Risks/study notes: unlike some standalone helpers, this relies on `enforce_ruleset()` rather than explicitly calling `prctl(PR_SET_NO_NEW_PRIVS)` in-place, so readers should inspect `common.h` externally if they need exact enforcement semantics.
