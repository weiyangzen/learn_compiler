# Research: sources/bpf-next/tools/testing/selftests/landlock/scoped_test.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/scoped_test.c`
- Purpose: minimal ABI validation for unknown Landlock scope bits.
- Key symbols: loops from highest bit down to `LANDLOCK_SCOPE_SIGNAL`, expecting `landlock_create_ruleset()` to fail with `EINVAL` for unsupported `.scoped` masks.
- Dependencies: Landlock UAPI, `common.h`, `prctl.h` include though not directly used here.
- Integration role: guardrail for scope-mask validation in kernel UAPI.
- Risks/study notes: intentionally narrow; it does not test valid multi-bit combinations, only rejection of unknown bits.
